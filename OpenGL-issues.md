## Issue with clicking pilot/controller/airport labels 
### Issue/Discussion
https://github.com/qutescoop/qutescoop/issues/46

### Acceptance criteria

Right clicking on labels draws a pilot's/airport's route(s).
Left clicking shows the info window (or a select box first if there are multiple clients in the area).

If "simple labels" (`Preferences => Display (general)`) is selected, the click spot area is very small and only in the bottom left corner of the label.


| Tested version | OS | GPU | driver | "simple labels" activated in preferences? | run as Admin | works? | user | notes
|---|---|---|---|---|---|---|---|---|
| v2.3.0 | Win 11 | NVIDIA GeForce RTX 2060 | Nvidia Game Ready 496.49/511.65 | does not change outcome | no | ❌ | @dsamuelis | occasionally works directly after boot
| v2.3.0 | Win 11 | NVIDIA GeForce RTX 2060 | Nvidia Game Ready 496.49/511.65 | does not change outcome | yes | ✅ | @dsamuelis |
| v2.3.0 | Win 11 | (laptop) |  | does not change outcome | | ✅ | @dsamuelis |
| v2.3.0-18 | Linux: Manjaro | Intel UHD Graphics 620 | i915 (Linux 5.16.2) | does not change outcome | | ✅ | @jonaseberle |