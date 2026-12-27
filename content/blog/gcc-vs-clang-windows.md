---
title: "GCC vs Clang on Windows: what the numbers measured"
date: 2026-12-27
draft: false
toc: true
description: "Comparing Qt 6.12.1 builds with GCC 15.1.0 and Clang 22.1.7 on Windows: build time, binary size, startup, parser benchmarks, active-load measurements, sanitizers and hardening flags."
---

In earlier Qt versions `windeployqt` only worked for `mingw_64` builds, so GCC was the default -- and only practical -- choice for the Windows server. Merging the `qt-deploy-script` branch made the other toolchain testable, so I took the shot: the same source and the same Qt version, built once with Clang's `llvm-mingw_64` package and once with GCC's `mingw_64` package. I measured build cost, artifact size, startup, memory, the protocol parser, an active Qt event-loop proxy, sanitizer runs and the resulting PE mitigations, mainly to see if there were any blind spots.

**TL;DR:** neither compiler produced a meaningful app-level speed difference. Most of the useful results were about correcting the measurements and finding where the two toolchains had quietly diverged.

## The setup

Both builds used Qt 6.12.1 and Ninja Multi-Config, Release configuration, on the same source revision.

| | Clang | GCC |
| --- | --- | --- |
| Compiler | Clang 22.1.7, `llvm-mingw2217_64` | GCC 15.1.0, `mingw1510_64` |
| Qt package | `Qt/6.12.1/llvm-mingw_64` | `Qt/6.12.1/mingw_64` |
| C++ runtime | `libc++`, `libunwind` | `libstdc++-6`, `libgcc_s_seh-1`, `libwinpthread-1` |
| Linker | `lld` | GNU `ld` |

The first link failure was useful: `lld` rejected `--no-copy-dt-needed-entries`, which the OpenSSF hardening module added unconditionally for Windows and Linux. The fix was not compiler-specific: `check_linker_flag` now probes the flag and only adds it when the linker accepts it.

A second difference appeared during configure. Clang passed the check for `-fsanitize=undefined` in both compile and link positions; GCC's link check failed. The hardening module therefore enabled UBSan in the Clang Release build and not in the GCC build. That made the first size and performance comparison unfair; the results below use builds with UBSan disabled on both sides unless stated otherwise.

## Build time, warnings and size

| Metric | Clang | GCC |
| --- | ---: | ---: |
| Clean build wall time | 34.6 s | 47.3 s |
| Sum of compile-step time | 154.5 s | ~259 s |
| Slowest object | 13.5 s | 28.6 s |
| Total warning lines | 177 | 53 |
| Project-source warnings | 4 (`-Wsign-conversion`) | 0 |
| CppWinRT warnings | 155 | 35 |
| Toolchain warnings | 18 unused `-fstack-clash-protection` | 18 `-fhardened not supported for this target` |
| `VGamepadPC.exe`, UBSan off | 502,784 B | 630,673 B |

The four Clang project warnings were all sign conversions: one in `mouseSim.cpp` and three in `server.cpp`. GCC produced none from project sources. Most warnings from both compilers came from generated CppWinRT headers.

One GCC build failed under full parallelism with `cc1plus.exe: out of memory allocating 65536 bytes`. A retry and a clean rebuild with lower parallelism passed, so this looks like peak-memory pressure with many parallel C++ compiles rather than a deterministic compiler failure.

The Clang executable was about 128 KB smaller once UBSan was off. With UBSan left on, as the default hardening configuration produces, it was 1.63 MB. Qt's own DLLs also differ between the two Qt packages; the GCC package's Qt DLLs are noticeably larger, so total deployed folder size is not a pure compiler result.

## Startup and idle memory

Twelve alternating runs per build, after warming the file cache, launching the GUI server and waiting for its main window:

| Metric | Clang | GCC |
| --- | ---: | ---: |
| Startup to window, median | 755 ms | 770 ms |
| Startup range | 715–906 ms | 732–889 ms |
| Idle working set | 41.2 MiB | 41.5 MiB |
| Idle private bytes | 12.7 MiB | 11.9 MiB |

That is a 2% startup difference and effectively identical memory use. Both builds opened and closed cleanly.

## The parser benchmark that lied

The first parser benchmark compared the Colfer gamepad unmarshal routine by compiling both the benchmark driver and the generated `Colfer.c` with each compiler. It said GCC was much faster: about 8.87 ns per unmarshal versus 12.91 ns for Clang.

That was mostly the benchmark loop, not the parser. Compiling the same driver with one compiler and swapping only the parser object reversed the result:

| Driver compiler | GCC parser | Clang parser |
| --- | ---: | ---: |
| GCC driver | 8.75 ns/op | 8.26 ns/op |
| Clang driver | 8.45 ns/op | 7.80 ns/op |

Clang's parser object was about 6–8% faster with the driver held constant. The benchmark was measuring the driver's generated loop code as much as the parser. Swapping one variable at a time was the only way to see that.

## Correctness checks

For the generated C parser I ran:

- 20,000 random gamepad states through marshal and unmarshal, checking every output field and every truncated input length.
- 200,000 random or malformed byte buffers, hashing return length, `errno` and output bytes from both compiler builds.
- The same corpus under Clang AddressSanitizer and UndefinedBehaviorSanitizer.

Both compiler builds produced the same output hash (`9d46f20d2cbda383`) and zero roundtrip or truncation failures. Clang's sanitizer run was clean. GCC's UBSan link support was unavailable in this MinGW package, so that side only got the differential test. This is good evidence against a miscompile on the tested inputs; it is not a proof for every possible input.

## Active load and the CPU-versus-latency trap

Starting the real server needs the GUI and injects OS input, which I did not want to drive from a benchmark. Instead I used a headless Qt proxy: `QTcpServer` and `QTcpSocket` handling loopback frames with the same Colfer parser, without the executor.

The first run of that proxy was noisy and misleading. Clang showed 531–953 ms of server CPU over 5 seconds while GCC showed 359–672 ms, and GCC sometimes used less CPU than the sum of per-frame latencies. Those are different clocks:

- **Latency** runs from a client timestamp to the server finishing parsing a frame. It includes client buffering, kernel and loopback transit, scheduling wait and event-loop wakeup.
- **Process CPU time** covers the whole connection window and includes Qt startup, socket receive, kernel work and event-loop wakeups. `GetProcessTimes` resolution is also coarse, around 15.6 ms here.
- **Callback busy time**, measured with QPC inside `readyRead`, isolates the parser loop from the rest.

In the corrected run the server was pinned to core 4 and the client to core 5. CPU was measured only between connect and disconnect, and an idle 5-second connection established the baseline. Idle CPU was essentially zero for both event loops.

| Rate | Tool | Runs | p50 µs | p95 µs | p99 µs | Callback busy | CPU total (min–max) | CPU util |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 125 Hz | GCC | 3 | 197.7 | 403.4 | 640.6 | 5.72 ms | 171.9 ms (125.0–171.9) | 3.44% |
| 125 Hz | Clang | 3 | 208.3 | 500.8 | 985.4 | 5.85 ms | 125.0 ms (62.5–125.0) | 2.50% |
| 1000 Hz | GCC | 5 | 165.4 | 373.0 | 1388.6 | 24.67 ms | 812.5 ms (640.6–1078.1) | 16.25% |
| 1000 Hz | Clang | 5 | 165.4 | 324.9 | 1095.9 | 24.42 ms | 812.5 ms (703.1–1015.6) | 16.25% |

At 1000 Hz the medians are identical: 165.4 µs p50 and 812.5 ms CPU over 5 seconds, or 16.25% of one core. The parser itself accounts for only about 24.5 ms of that CPU; the rest is Qt event-loop, socket and kernel work. At 125 Hz the sample size is small and the CPU timer is coarse, so the differences there are not meaningful.

The earlier discrepancy disappeared once the measurement window, CPU affinity and baseline were controlled. That says more about benchmark setup than about either compiler.

## Sanitizers and hardening

A Clang ASan + UBSan build of the full server started and closed cleanly with no reports. Its startup took 4.8 s and idle RSS reached 244 MiB, compared with 0.75 s and 41 MiB for the normal build. That cost is expected for an instrumented diagnostics build and is another reason UBSan should not be enabled silently in a Release build.

The PE audit also found real flag differences:

| Property | Clang | GCC |
| --- | --- | --- |
| ASLR, high-entropy VA, NX/DEP | yes | yes |
| Stack protector active (`__stack_chk_fail`) | yes | yes |
| `-fstack-clash-protection` | ignored warning | applies |
| `-fhardened` | not applicable | ignored warning |
| `-fzero-init-padding-bits=all` | not emitted | yes |
| `-ftrivial-auto-var-init=zero` | yes | yes |
| PE load config | present; GuardCF pointers but empty CF table | absent |
| `_FORTIFY_SOURCE=3` defined | yes | yes |
| Fortified `_chk` imports observed | none | none |

Both binaries get the stack cookie, ASLR, high-entropy VA and DEP. Clang emits a load config with GuardCF check pointers, but the CF function table is empty. `_FORTIFY_SOURCE=3` is defined by both builds, yet no fortified imports appeared in either executable, so it is mostly inert with this MinGW runtime. The hardening setup is doing some useful work, but it is not consistent across the two compilers yet.

## Findings

- **No runtime winner.** Startup, idle memory and paced protocol latency are effectively equal. The parser is a small part of the pipeline; Clang's parser object was slightly faster, while build speed and binary size also favored Clang once UBSan was out of the Release build.
- **The benchmark harness is part of the result.** Swapping parser objects separately from the driver and pinning/isolating the CPU changed the conclusions.
- **Separate latency from CPU.** The per-frame latency sums and process CPU totals answer different questions. Measure the window, subtract idle, and pin when comparing.
- **Fix the hardening configuration.** The Clang-only Release UBSan, ignored `-fstack-clash-protection`, and ignored `-fhardened` should be made explicit instead of left as configure-time surprises.

This started as a blind-spot check, not a migration plan. Clang/`llvm-mingw_64` builds faster and produces the smaller executable once UBSan is disabled; GCC produced cleaner project-source warnings. Nothing measured here shows an app-level runtime reason to switch. The useful output was finding the blind spots: the benchmark harness confound, the CPU-versus-latency trap, the Release UBSan surprise, and the hardening flags that each compiler silently ignores. Those flags need an explicit cleanup pass before either toolchain's Release output is final.

**Afterword:** I know that the transport (WiFi, USB, etc.) is the real bottleneck. The measurements here are about compiler differences, not about the overall system performance.
