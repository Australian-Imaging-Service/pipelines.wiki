### Problem
Pytest fails during a pipeline unit test with the message

`Exception has occurred: ConnectionError       (note: full exception trace is shown but execution is paused at: _run_module_as_main)
('Connection aborted.', RemoteDisconnected('Remote end closed connection without response'))
  File "/Users/ant/Projects/Venv/Arcana/lib/python3.8/site-packages/urllib3/connectionpool.py", line 440, in _make_request
    httplib_response = conn.getresponse(buffering=True)`

### Environment
MacOs

### Solution
The imaging pipelines typically run for multiple hours. The computer could go to sleep during the test, which could cause the disconnection with the local XNAT instance.
It is possible to prevent a Mac from sleeping.

Go to Setting -> Battery -> Power adapter and check "Prevent your Mac from sleeping automatically when the display is off"
<img width="780" alt="image" src="https://user-images.githubusercontent.com/38680187/177700584-537ee3c6-2a2b-4cd0-ab3f-3db19ed0e1e2.png">

