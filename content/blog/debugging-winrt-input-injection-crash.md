---
title: "The Jump to Nowhere: Debugging an Intermittent WinRT Input-Injection Crash"
date: 2026-12-28
draft: false
math: true
toc: true
description: "Chasing 0x11d00000002, a misleading symbol, and a race hidden by breakpoints in XboxgipSynthetic.dll."
---

## Background

VirtualGamePad lets you use your phone as a gamepad for games on your PC.  
For players, a crash when clicking <kbd>Start Server</kbd> is annoying.  
For me, the developer, it is worse: I cannot reliably use _**my own app** on **my own machine**_ without closing and reopening it until it works.

Players reported the same trouble -- the window freezing or closing before the server starts, or an error saying the gamepad could not be created -- in [VirtualGamePad #10](https://github.com/kitswas/VirtualGamePad/issues/10#issuecomment-3867190268) and [VirtualGamePad-Mobile #30](https://github.com/kitswas/VirtualGamePad-Mobile/issues/30). Gamepad mode is marked experimental on Windows because it relies on a Windows feature that is still in preview, and the same failure is tracked upstream in [microsoft/microsoft-ui-xaml#8639](https://github.com/microsoft/microsoft-ui-xaml/issues/8639) and [#10860](https://github.com/microsoft/microsoft-ui-xaml/issues/10860). The usual advice was to relaunch the app a few times -- often 3–5 tries -- until it stuck.

I got tired of accepting that workaround. So I decided to dig into what Windows was doing wrong.

If you are only here to play, the retry workaround above is still all you need. The rest of this post is about finding and proving the cause.

## TL;DR

- A Desktop app calling `InputInjector::InitializeGamepadInjection()` crashed intermittently with an execute access violation, where `RIP` was either `0` or a garbage address like `0x11d00000002`.
- Minidumps pointed the stack at `XboxgipSynthetic!SyntheticController_UnregisterReportCallback`. That was wrong: it's the last export in the DLL, so every private function after it got misattributed.
- Fetching the matching PDB from Microsoft's public symbol server revealed the real path: `SyntheticController::Connect` $\to$ `_sendTargetProcess` $\to$ `GipHandle::_sendIoctl` $\to$ `DeviceIoControl(0x40001C1C)`.
- Breakpoints on the DLL's exports made the crash vanish. Without them, `cdb` crashed within seconds. That's the signature of a race, not a bad argument.
- Two separate defects exist. Skipping the target-process IOCTL stopped the initialization crash but unmasked a deterministic exit-time `0xC000000D` inside `ControllerFactory::_cleanup`.
- A diagnostic two-patch DLL got through a full start $\to$ inject $\to$ stop $\to$ exit cycle once. It is a feasibility proof, not a fix. The findings are written up for upstream triage on microsoft/microsoft-ui-xaml #8639 and #10860.

---

## The symptom

VirtualGamePad-PC 0.5.0 is a Qt 6 desktop app that exposes a phone as a virtual gamepad. From its main menu you click Start, and the app constructs a `GamepadInjector`, which calls `InputInjector::TryCreate()` and then `InitializeGamepadInjection()`. The call goes through `InputInjectionBroker.dll` into `C:\Windows\System32\xboxgipsynthetic.dll`.

When the crash fires, the app log stops right after `GamepadInjector constructor called`, never reaching "Input injector created successfully". Sometimes it worked: one cycle in the same log file succeeded at 22:14:52 and uninitialized cleanly at 22:14:53, and the next attempt died. In normal launches the failure recurred over a two-hour window, producing ten minidumps and two full-memory dumps from independent runs.

The exception code was always `0xC0000005`, with parameter `[0] = 8` (`EXCEPTION_EXECUTE_FAULT`). The interesting part was the address:

```text
VGamepadPC.exe.20640.dmp   c0000005   ExceptionAddress 0x0000011d00000002
VGamepadPC.exe.10900.dmp   c0000005   ExceptionAddress 0x000001f400000002
VGamepadPC.exe.22864.dmp   c0000005   ExceptionAddress 0x0000024a00000002
```

In the two full dumps, the exception address was exactly `0`. That's a strange pair of facts: the same bug produces both a null jump and a jump to a heap-flavoured address whose low DWORD is always `...00000002`.

This isn't new to the outside world. microsoft/microsoft-ui-xaml #8639 ("Problems with Input Injection") reports crashes with repeated `TryCreate` calls and with `Initialize` after `Uninitialize` on the same instance. #10860 ("InitializeGamepadInjection causes app hang+crash intermittently") describes an Initialize/Inject/Uninitialize loop failing 20–40% of the time on Windows 25H2. Neither had been matched to the failing binary's private symbols.

## A misleading symbol and the last-export trap

The first stack walks were useless. `!analyze -v` and cdb kept printing frames like:

```text
XboxgipSynthetic!SyntheticController_UnregisterReportCallback+0x9250
```

A 36-kilobyte function? The export table tells a different story. `XboxgipSynthetic.dll` exports exactly 14 symbols between RVA `0x5FF0` and `0x6370`, and the last one is `SyntheticController_UnregisterReportCallback`. Everything after `0x6370` is private internal code with no public symbol -- and debuggers fall back to "nearest preceding export", which is always that one.

Even objdump does it: the `_sendTargetProcess` call at `0x18000CE45` renders as `call 0x18000f5c0 <SyntheticController_UnregisterReportCallback+0x9250>`. The actual function body of `UnregisterReportCallback` is 54 bytes. Public issue threads showing `UnregisterReportCallback+0xNNNN` are really snapshots of whatever internal function happens to be executing. That's why the public reports kept pointing at the wrong place.

The fix was to get the PDB. The DLL's debug directory points at `XboxgipSynthetic.pdb`, PE GUID `FA908D3B-54C6-E78B-AC9F-9481F36986B0`, age 1. Microsoft's public symbol server indexed it. Loading it into the dump turned the private frames into names:

| RVA | Symbol |
| --- | --- |
| `0x7464` | `ControllerFactory::Connect` |
| `0xCCE4` | `SyntheticController::Connect` |
| `0xF5C0` | `SyntheticController::_sendTargetProcess` |
| `0xFC0C` | `GipHandle::_sendIoctl` |
| `0xAD94` | `ControllerFactory::_cleanup` |
| `0x146D0` | dynamic atexit destructor for `ControllerFactory::s_ControllerFactory` |

The PDB also exposed smaller gems: a function named `_pollIOCompletetion` (yes, that spelling), and `IOCPWorkerThreadInterface::~IOCPWorkerThreadInterface`, which logs "Thread was not shutdown before interface destruction" and then calls `TerminateThread`. Hold that thought.

## The full dump: a clean stack and a clue in the raw memory

Minidumps were not enough. With `RIP = 0`, there is no leaf frame and no unwind entry for it; everything above is recovered by scanning the stack, and the bogus first slot confuses the heuristics. `IP_ON_HEAP` and a `FAILURE_BUCKET_ID` of `..._unknown.dll!noop` are the giveaway.

Two full dumps (pid 1572 and pid 4832) told a cleaner story:

```text
ExceptionAddress: 0000000000000000
ExceptionCode:    c0000005 (Access violation)
Parameter[0]: 0000000000000008  (EXCEPTION_EXECUTE_FAULT)
Attempt to execute non-executable address 0000000000000000
```

The stack scan landed on real code addresses:

```text
00000036`c62fb170  00007ffd`8b2cce4a  XboxgipSynthetic!SyntheticController::Connect+0x166
...
XboxgipSynthetic!ControllerFactory::Connect+0x218
```

`SyntheticController::Connect` starts at RVA `0xCCE4`, so `+0x166` is `0xCE4A` -- the instruction immediately after `call _sendTargetProcess`. And the raw stack below it still held `_sendIoctl`'s frame: the return address after `call [DeviceIoControl]` (`0xFCA1`), the IOCTL code `0x40001C1C`, and a pointer to a static vtable at RVA `0x160F8` for a stack-resident request object. The picture is the Connect $\to$ `_sendTargetProcess` $\to$ `_sendIoctl` $\to$ `DeviceIoControl` path, with an indirect transfer to nowhere somewhere inside it.

The second dump confirmed it with different ASLR and heap layout. In both dumps:

- `RSI` held `0x15b00000002` / `0x17300000002` -- the same `(heap-high << 32) | 2` shape as the minidump fault addresses.
- `RBP` equalled the main thread ID (`0x1d78` / `0x232c`).
- Eight threads sat in `ControllerFactory::_pollIOCompletetion` waiting on an IOCP port.

The obvious hypothesis is a null function pointer. But the indirect calls in `_sendIoctl` go through `guard_dispatch_icall`, and all four statically reachable targets in the stack request's vtable are non-null image addresses (`0x10360`, `0x10380`, `0x10460`, `0x10380`). A fifth dispatch (`0xFCE0`) is gated on a boolean that `_sendTargetProcess` always sets to false. A null slot in static data therefore doesn't fit. Neither does `[this+0x48]` being null: dereferencing that at `0xF601` would be a read AV at RIP `0xF601`, not an execute AV at zero.

What fits better is a dynamic pointer -- a callback, a vtable read from a freed or half-initialized object, or a return address -- that has been overwritten. The `...00000002` shape suggests a small type/opcode value adjacent to heap-region bits. The exact faulting instruction was never captured. There is no unwind record for a leaf frame at `RIP = 0`, so this remains a well-supported inference, not a proven instruction-level root cause.

## Breakpoints that hide the bug

Here is the experiment that reframed everything.

Running the app under `cdb` **without** breakpoints crashed within seconds, with the garbage addresses (`0x23c00000002`, `0x1e500000002`, `0x21900000002`).

Running the same app under `cdb` **with** breakpoints on the `XboxgipSynthetic` exports produced no initialization crash at all: twelve full cycles of `CreateController`/`Connect`/`Disconnect`/`RemoveController`, seven each of `RegisterReportCallback`/`UnregisterReportCallback`, zero access violations. The process later died on a _different_ exception -- more on that below.

> [!ASIDE]
> Ho! Playing hide-and-seek. ( ͡° ͜ʖ ͡°)

Breakpoints stop the main thread at each export and let it resume only after a debugger round-trip. That serializes the main thread against the DLL's background activity: eight IOCP worker threads, plus the threadpool timer that `Connect` arms (`_statusTimerCallback`, RVA `0xF690`) before making the risky call, plus per-device timers. If slowing the main thread makes the crash disappear, the bug is timing or lifetime related. It is not a deterministic bad argument.

> [!ASIDE]
> Why do programmers drive slowly?  
> To avoid races. XD

A crash that disappears under the debugger is still a crash. The breakpoints changed the schedule.

## One symptom, two bugs

To test whether the target-process IOCTL was involved, I patched a copy of the DLL. In `SyntheticController::Connect`, at RVA `0xCE45`:

```text
original:  E8 76 27 00 00    call 0x18000F5C0   ; SyntheticController::_sendTargetProcess
patched:   31 C0 90 90 90    xor eax,eax; nop; nop; nop
```

The call is skipped and `EAX = 0`, so the caller takes the success branch. Call this POC1. It is diagnostic only: the controller is never told which process to inject into, so it cannot be a fix.

Result: three app launches, no initialization crash. The log for pid 17476 shows six successful `InitializeGamepadInjection` cycles. But the three new full dumps from those runs showed something else entirely -- a `0xC000000D` (`STATUS_INVALID_PARAMETER`) raised at process exit:

```text
ntdll!TppRaiseInvalidParameter+0x6b
...
combase!RemoteReleaseRifRef+0x118
combase!CStdIdentity::~CStdIdentity+0xd5
combase!CStdIdentity::CInternalUnk::Release+0x1e1
XboxgipSynthetic!ControllerFactory::_cleanup+0x68      (return at RVA 0xADFC)
XboxgipSynthetic!ControllerFactory::~ControllerFactory+0x12
XboxgipSynthetic!`dynamic atexit destructor for 'ControllerFactory::s_ControllerFactory''+0x22
ucrtbase!execute_onexit_table+0x3d
XboxgipSynthetic!dllmain_crt_process_detach+0x45
ntdll!LdrShutdownProcess+0x17f
```

The exit crash was already present in earlier data: five of the ten minidumps from before any patching showed the identical `TppRaiseInvalidParameter` signature, and so did the breakpoint-only `cdb` run. It had simply been masked by the initialization crash, which kills the process first.

The mechanism is independent. At process detach, the DLL's atexit destructor for the factory singleton runs `~ControllerFactory` $\to$ `_cleanup`, which releases a COM identity reference through `guard_dispatch_icall` at `0xADF7`. That reaches `RemoteReleaseRifRef` $\to$ LRPC $\to$ `rpcrt4!LRPC_CASSOCIATION::EnableAsync` $\to$ `TpAllocAlpcCompletionEx`. Creating an ALPC completion through the threadpool during `LdrShutdownProcess` fails, and `ntdll` raises `0xC000000D`. The DLL is doing cross-process COM RPC from a static destructor during loader shutdown.

## The combined patch and what it proves

POC2 adds one byte to POC1: RVA `0x146D0`, the first byte of the dynamic atexit destructor (`40 53 48 83 EC 20 ...` $\to$ `C3`, i.e. `ret`), skipping `ControllerFactory` cleanup at detach altogether.

Getting the loader to use a patched DLL took a detour. An app-local copy next to `VGamepadPC.exe` was ignored: `lmf m XboxgipSynthetic` showed the process mapped `C:\Windows\System32\XboxgipSynthetic.dll`, and dump 4832's loaded-memory bytes at RVA `0xCE45` were still the unpatched `E8 76 27 00 00`. So for the validation run the patched DLL (SHA256 `743000D7…C58162`) was temporarily placed in System32, the app was launched once as administrator, and a mobile client was attached.

The result: no initialization crash, no exit crash, gamepad injection worked. The original System32 DLL was then restored and hash-verified (`2D34D8FF…6CE8A`, bytes at `0xCE45` and `0x146D0` back to original).

What this establishes:

1. The initialization crash lives on the `Connect` $\to$ `_sendTargetProcess` $\to$ `_sendIoctl` $\to$ `DeviceIoControl(0x40001C1C)` path, or in state that call sets up. Background threads created around it are the likely source of the bad pointer.
2. The exit crash is real, deterministic, and independent.
3. The two can be isolated with byte patches, which is useful evidence for whoever owns the code.

What it does **not** establish is a fix. Limitations:

- POC2 is a single successful run. The initialization crash is intermittent. One pass proves feasibility, not reliability.
- POC1 skips `_sendTargetProcess` entirely. The real fix must keep the target-process IOCTL and fix whatever corrupts it.
- POC2's `ret` leaks and skips all `ControllerFactory` cleanup, including COM release. The real fix must tear COM down before detach, or avoid RPC during `DLL_PROCESS_DETACH`.
- Replacing a System32 DLL is a test technique on one machine, not a deployment recommendation.
- The analysis covers the 10.0.26100-era binary (PE timestamp `afcadb00`). Windows 25H2/26300 may ship a different one.

## What a proper fix looks like

For the initialization crash, the upstream owner should look at `SyntheticController::Connect` and its shared state with the worker threads: the handle/object at `+0x48`, the timer handles at `+0x120`, the device vector at `+0x160..+0x168`, and the target state at `+0x180`. Either the Connect path needs to synchronize against `_statusTimerCallback` and `_pollIOCompletetion` (and teardown), or those callbacks must not be able to observe a half-built controller. The `TerminateThread` fallback in the worker destructor is another red flag: killing a worker that may hold locks or be mid-callback leaves containers and lock state inconsistent. Signal-and-join is the safer pattern. And rather than crash, Connect should validate prerequisites and return a failure HRESULT.

For the exit crash, `s_ControllerFactory`'s destructor should not release COM identities via RPC from an atexit table during `LdrShutdownProcess`. Release them deterministically earlier -- at `UninitializeGamepadInjection`, at last controller removal, or via an explicit shutdown entry point -- or detach proxies without remote calls during process detach.

Both fixes deserve regression coverage: repeated Initialize/Inject/Uninitialize loops (the #10860 repro is about fifteen iterations), repeated `TryCreate`, Initialize-after-Uninitialize on the same instance, and a clean process exit after injection.

## Lessons learned

- **Get the PDB before you trust a stack.** The symbol that appears in every public report was a last-export artifact. `UnregisterReportCallback+0x9250` was not `UnregisterReportCallback`.
- **When `RIP` is zero or garbage, take a full dump.** Minidumps couldn't unwind the leaf frame, and `!analyze` produced `unknown!noop`. The full dumps had the stack scan, the retained `_sendIoctl` frame, and the IOCTL code still on the stack.
- **Breakpoints can hide races.** A crash that vanishes under the debugger tells you the timing matters. Trust the no-breakpoint `cdb` runs, not the polite ones.
- **Expect more than one bug.** Fixing the first crash just revealed the second one that had been sharing the same dump folder. Separate exception codes, separate stacks, separate fixes.
- **A diagnostic patch is not a fix.** POC1 and POC2 were worth building because they isolated two paths. They are not shippable.

## Status

Nothing here claims a Microsoft fix exists. The 10.0.26100 binary still showed both behaviours as of this investigation. The findings, matching PDB, two full dumps, and the POC validation have been written up for triage, tied to microsoft/microsoft-ui-xaml #8639 and #10860. The useful asks: confirm whether the Connect/IOCTL race has an upstream fix, review the `TerminateThread` fallback and the COM release during `LdrShutdownProcess`, and publish symbols for `XboxgipSynthetic.dll` so the next crash report points at the real function.

---

_Evidence and full details are in the accompanying findings report. Environment: Windows 11, `XboxgipSynthetic.dll` PE GUID `FA908D3B-54C6-E78B-AC9F-9481F36986B0`, VirtualGamePad-PC 0.5.0._
