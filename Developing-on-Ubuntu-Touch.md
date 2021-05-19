Guidelines for developing on Ubuntu Touch. Will be updated as we figure things out.

Warning: Do not let the phone fully discharge! Otherwise it might enter a weird boot state.

### Enable Debug Mode
[On the phone] Navigate to Settings -> About -> Developer Mode. Toggle developer mode on. Now when you connect your phone to your computer, it should be recognized.

### Get started with adb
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

### Enable R/W mode
By default, the UT root is read-only. To enable writes: 

`sudo touch /userdata/.writable_image` \
`sudo reboot`

Based on: https://ubports.com/blog/ubports-news-1/post/terminal-chapter-3-3073

### Remount apt cache
By default, the apt-get cache is located at `/var/cache/apt`, but there isn't enough space in this partition for installing packages. To fix this, reroute the cache to /tmp:

`cd /tmp` \
`mkdir apt` \
`cd apt` \
`mkdir partial` \
`sudo nano /etc/apt/apt.conf` \
Add this line (make sure to keep the semi-colon):
`dir::cache::archives /tmp/apt;` \
`sudo apt-get update` \
`sudo apt-get upgrade` 

After that it's a good idea to run `sudo apt-get autoclean && sudo apt-get autoremove` every so often to clean the cache and remove unused packages.
Also periodically run `sudo rm /var/lib/upower/*dat`

From: https://abz89.wordpress.com/2010/02/11/change-an-apt-cache-folder-location/
### Repartition the drive
https://github.com/KDE/plasma-phone-dev-setup/commit/cce4f0dfe403b871a204bf8277501d15da53cec0#diff-16640cedf7044e5f5b3474cca779801e263f250dd88bd12929dbedaf7345eb0b
### MISC dependencies
`gcc-multilib`
`build-essential`
`python3-dev`
`git`

### Known issues
- [Resolved, I think] If you let the phone die, it may enter a weird boot state where it just shows the google logo; if this happens, you have to open up the back and unplug/replug the battery, then enter recovery mode

- restarts every so often
- [Not resolved] Internet not working? Even though it says it's connected -> one fix is `sudo service network-manager restart`