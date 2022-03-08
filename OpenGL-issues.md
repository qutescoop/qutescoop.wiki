## Issue with clicking pilot/controller/airport labels 
### Issue/Discussion
https://github.com/qutescoop/qutescoop/issues/46

### Acceptance criteria

Right clicking on labels draws a pilot's/airport's route(s).
Left clicking shows the info window (or a select box first if there are multiple clients in the area).

If "simple labels" (`Preferences => Display (general)`) is selected, the click spot area is very small and only in the bottom left corner of the label.

It has been reported that the clickspots have a vertical offset (~ 50px above the label).

| Tested version | OS | GPU driver | GL_RENDERER | GL_VERSION | "simple labels"? | run as Admin | works? | user | notes
|---|---|---|---|---|---|---|---|---|---|
| v2.3.0 | Win 11 | Nvidia Game Ready | NVIDIA GeForce RTX 2060 SUPER/PCIe/SSE2 | 4.6.0 NVIDIA 496.49 and 511.65 | both | no | ❌ | @dsamuelis | occasionally works directly after boot; If I run SimAirport, close it and then start Qutescoope: no offset; If I run Chrome, close it and then start Qutescoop: vertical offset
| v2.3.0 - 2.5.0-x | Win 11 | Nvidia Game Ready | NVIDIA GeForce RTX 2060 SUPER/PCIe/SSE20 | 4.6.0 NVIDIA 496.49 and 511.65 | both | no | ❌ | @dsamuelis | When problem surfaces, offset of reported mouse position is (+8, +31). `mapFromGlobal()` from test builds looks good.
| v2.3.0 | Win 11 | (laptop) | Intel(R) Iris(R) Xe Graphics| 4.6.0 - Build 27.20.100.9621 | both | no | ✅ | @dsamuelis |
| v2.3.0 | Win | | NVIDIA GeForce GTX 1060 6GB/PCIe/SSE2 | 4.6.0 NVIDIA 511.65 | both | no | ✅ | @diibify |
| v2.3.0-18 | Linux: Manjaro | i915 (Linux 5.16.2) | Mesa Intel(R) UHD Graphics 620 (KBL GT2) | 4.6 (Compatibility Profile) Mesa 21.3.4 | both | no | ✅ | @jonaseberle |
| v2.3.0-17 | Linux: Manjaro | amdgpu (Linux 5.16.2) | AMD RENOIR (DRM 3.44.0, 5.16.2-1-MANJARO, LLVM 13.0.0) | 4.6 (Compatibility Profile) Mesa 21.3.4 | both | no | ✅ | @jonaseberle |
| v2.3.0-17 | Linux: Ubuntu 20.4 | i915 (Linux 5.4.0) | Mesa DRI Intel(R) HD Graphics 520 (SKL GT2) | 3.0 Mesa 21.0.3 | both | no | ✅ | @jonaseberle |
| v2.3.0 | Win10 21H1 | | NVIDIA GeForce GTX 1660 SUPER/PCIe/SSE2 | 4.6.0 NVIDIA 497.09 | no | no | ❌ | @droesen | works "sometimes"