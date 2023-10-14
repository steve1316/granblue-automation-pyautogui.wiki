# Prerequisites before proceeding

1. [Python 3.8.3 (any version higher than this breaks PyTorch) (In addition: make sure Install to PATH is selected)](https://www.python.org/downloads/release/python-383/)
2. [Granblue Fantasy account](http://game.granbluefantasy.jp/)
3. [Twitter Developer account (optional, needed to farm Raids)](https://developer.twitter.com/en)
4. [VMware Workstation Player (optional, if your computer is strong enough to support virtualization)](https://www.vmware.com/products/workstation-player.html)
5. [Microsoft Edge WebView2](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) (Windows 11 comes with this by default. Failure to install this leads to nothing showing up on the screen when the executable is launched.)
6. [Microsoft Visual C++ 2015-2019 Redistibutable (x64)](https://docs.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170)
7. 1080p or 1440p screen resolution at 100% window scaling.

# Install Instructions
Open a command terminal inside the /backend/ folder with the method of your choice or by holding SHIFT + RMB and selecting `Open Powershell window here` and then execute the following commands one-by-one or run the last one to install all of these requirements: 
```
pip install -r requirements.txt
```

# Common Problems
> MemoryError while running the install command in a Virtual Machine.

1. From user reports, increasing RAM for the virtual machine to 16GB will allow the installation to finish. Then you can drop it back down to 8GB afterwards.

> Something along the lines of "could not find any instance of Visual Studio" or any mention of the words "Visual Studio"

1. Install [Visual Studio 2019 Community](https://learn.microsoft.com/en-us/visualstudio/releases/2019/release-notes) and select `Desktop development with C++`. Then run the install command again.

![wordpad_WPxzm7pXsi](https://user-images.githubusercontent.com/18709555/211752454-a86468b9-3d00-49dd-8895-bbae8b8c2bba.png)

> Nothing shows up when running the .exe file.

1. [Microsoft Edge WebView2](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) was not installed yet from Step 5 in the Prerequisites section above.

> Something along the lines of "AttributeError: partially initialized module 'cv2' has no attribute 'gapi_wip_gst_GStreamerPipeline' (most likely due to a circular import)"

1. Try running the following commands instead:

```python
pip install --upgrade pip setuptools wheel --user
pip install opencv-python
pip install -r requirements.txt
pip install "opencv-python-headless<4.3" # Or do pip install opencv-python-headless==4.5.4.60 if this line did not fix the issue.
```

> pyautogui.PyAutoGUIException: PyAutoGUI was unable to import pyscreeze. (This is likely because you're running a version of Python that Pillow (which pyscreeze depends on) doesn't support currently.) Please install this module to enable the function you tried to call.

1. One solution by a user is to run the following:

```python
pip install --upgrade pyautogui
pip install --upgrade pillow
```