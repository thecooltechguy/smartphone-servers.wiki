Guidelines for developing on Ubuntu Touch. Will be updated as we figure things out.
### Enable Debug Mode
[On the phone] Navigate to Settings -> About -> Developer Mode. Toggle developer mode on. Now when you connect your phone to your computer, it should be recognized.

### Getting started with adb
More detailed instructions here: https://sturmflut.github.io/ubuntu/touch/2015/05/08/hacking-ubuntu-touch-part-4-developer-mode-and-ADB/

`adb start-server` \
`adb devices`

You should now see a device listed. If no devices are listed, your machine isn't recognizing the phone.

`adb get-state` 

This will prompt you to check the phone for a dialogue box. Click 'enable' on that box. 

You can now:

Open a shell on the device with:

`adb shell` 

Copy files to/from the device with:

`adb push <local source> <phone dest>` \
`adb pull <phone source> <local dest>` 

### Enabling R/W mode
By default, the UT root is read-only. Follow these instructions to enable writes: https://ubports.com/blog/ubports-news-1/post/terminal-chapter-3-3073

### Known issues
- [Resolved, I think] If you let the phone die, it may enter a weird boot state where it just shows the google logo; if this happens, you have to open up the back and unplug/replug the battery
- [Not resolved] Internet not working? Even though it says it's connected -> fixed by power cycling, but don't know how to prevent
- Very little space allocated to system's folders like /var, should probably repartition the disk (since SD cards aren't an option)