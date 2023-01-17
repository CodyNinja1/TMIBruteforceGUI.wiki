# The TMIBruteforceGUI Error Guide

If an error you are getting isn't on here, please open an issue

## Errors related to PIP

If you are getting an error related to pip while trying to install the requirements (through requirements.txt), try installing it through `python -m pip install -r requirements.txt` instead of `pip install -r requirements.txt`

If that doesn't work, and there's an error related to GLFW, install the Visual C++ Build Tools: https://visualstudio.microsoft.com/visual-cpp-build-tools/

## Script crashing or any script error
There shouldn't be any errors while running the script, please open an issue if this occurs and we'll try to fix it

## Script not connecting to TMI
Try restarting your game, your TMI ID might be TMInterface1 (or higher) instead of TMInterface0

If you don't want to restart your game, open the script like this in your command prompt/terminal: `python bf_gui.py script_id`, script_id is usually 1
