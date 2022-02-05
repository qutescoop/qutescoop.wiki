## Issue with clicking pilot/controller/airport labels 
### Issue/Discussion
https://github.com/qutescoop/qutescoop/issues/46

### Test criteria

Right clicking on labels draws a pilot's/airport's route(s).
Left clicking should show the info window.


| Tested version | OS | GPU | driver | "simple labels" activated in preferences? | run as Admin | works? | user
|---|---|---|---|---|---|---|---|
| v2.3.0 | Win11 | NVIDIA GeForce RTX 2060 | Nvidia Game Ready 496.49/511.65 | does not change outcome | no | ❌ | @dsamuelis 
| v2.3.0 | Win11 | NVIDIA GeForce RTX 2060 | Nvidia Game Ready 496.49/511.65 | does not change outcome | yes | ✅ | @dsamuelis 
| v2.3.0 | Win11 | (laptop) |  | does not change outcome | | ✅ | @dsamuelis 
| v2.3.0-18 | Linux:Manjaro | Intel UHD Graphics 620 | i915 (Linux 5.16.2) | does not change outcome | | ✅ | @jonaseberle 