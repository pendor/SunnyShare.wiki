# ToDo list in no particular order...

* Readme support: Allow a readme.txt or similar to be displayed on the index from each shared directory.
* Remove extra index config from lighttpd: Some left over config to clean up
* Minidlna: stream media directly from box
* Show / hide content: Add some ability to hide & restore certain shared content
* Add config to associate to an existing wifi and work on LAN instead of creating an access point.
* Admin page (to control hostap/client mode, hiding, etc.)
* Cache directory listing in index.html pages.  Have upload renew & replace.  Leave 404 handler as a fall-back.
* Tag file for password: Maybe support .htaccess or something to allow password protecting directories.
* Block direct requests for tag files: Make sure .noupload, etc. can't be retrieved.
* Convert the chat thing to a announcement / sticky notes board?  Just UI change, but might be better received.
* De-fang the initial boot / wipe the USB stick routines a bit.
* See if hardware can both connect to an AP and also serve as another AP.  Bridge mode maybe?
* Configure "home" AP.  Check for beacon at startup & periodically.  Connect (and if necessary disable AP) if available.  Allows logging in from home w/o switch to dead-end WiFi or wired ethernet.
* Add rsync => Auto rsync to "home" when detects home wifi.