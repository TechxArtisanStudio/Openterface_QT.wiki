1. Video Not Displaying Properly
If the video is not displaying correctly, please perform the following checks:

- On Windows: Open the built-in Camera app to verify if the camera is functioning properly.
- On Linux: Use a media player such as VLC to test the camera feed.
If the video still does not play correctly:

Check the camera drivers on your system (Windows or Linux). Make sure the appropriate drivers are installed and up to date.
If the video plays normally in the Camera app (Windows) or VLC (Linux):

Verify that the device name is correct. Our device is named openterface.
- On Linux, run lsusb in the terminal to check for the presence of the openterface device.
- On Windows, open Device Manager and look under the Cameras or Imaging devices section for a device named "openterface".
If you cannot find the openterface device listed:

It's possible that your firmware is outdated. Please navigate to Advanced → Firmware Update to update the device firmware.