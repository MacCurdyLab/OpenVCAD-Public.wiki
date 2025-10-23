# Installing OpenVCAD Studio

## Windows Install 
### Step 1: Install Python 3.12
OpenVCAD requires a very specific version of Python. Visit [this website](https://www.python.org/downloads/release/python-3128/) to download version 3.12.8. Make sure to scroll to the bottom of the page and select the appropriate installer for your system.

While installing make sure to select this option:
![images/image.png](images/image.png)
![image.png](images/image%201.png)
Then select these options and “install”:
![image.png](images/image%202.png)
After installing Python you need to make sure that all of the correct environment variable are setup. On Windows, search for `“Edit the system environment variables”`. When it opens, click on `“Environment Variables”`
![image.png](images/image%203.png)
Under `System variables` look for `PYTHONPATH`. If you have it, you are good to go to the next section. If you do not, click the `New...` button.
![image.png](images/image%204.png)
Fill out the new variable like so. The path should match where you installed Python to.
![image.png](images/image%205.png)

### Step 2: Install OpenVCAD (Windows)
[Download OpenVCAD from here.](https://github.com/MacCurdyLab/OpenVCAD-Public/releases)

Extract the zip to a folder of your choosing. Inside will be two sub folders: `libvcad` and `studio`. The `libvcad` folder contains OpenVCAD core and the Python library. `studio` contains the actual OpenVCAD Studio program. 

To start the program navigate to `studio` and find `VCAD_Studio.exe` to run. Note, you can right click and click `Show more options`  and `Create shortcut`. You can copy this shortcut to anywhere you want for easier access (for example your desktop).

> ⚠️ If OpenVCAD fails to start because of a missing .dll file, you may need to run `vc_redist.x64.exe` inside of `studio` first to install some dependencies. 

## macOS Install
> Note: We currently support Apple Silicon Macs only. This release will not work on older Intel-based Macs.

The macOS version of OpenVCAD Studio is currently a development release. It is not signed with a full Apple certificate and may trigger security warnings.

**Follow the instructions below to install VCAD Studio on macOS and apply the necessary workaround:**
> Note: OpenVCAD requires Python 3.13 to be installed via `brew install python@3.13`
1. Download the `.dmg` file from the [latest release on GitHub](https://github.com/MacCurdyLab/OpenVCAD-Public/releases).
2. Open the `.dmg` file. A window will appear — drag `VCAD_Studio.app` into the Applications folder.
3. Open Terminal and navigate to the Applications folder:`cd /Applications/`
4. Run the following command to remove the quarantine flag (added by your web browser):`xattr -d com.apple.quarantine VCAD_Studio.app`
5. You can now launch VCAD Studio from Launchpad.
