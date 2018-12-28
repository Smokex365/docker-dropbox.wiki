**Errors**

**_`Unable to monitor entire Dropbox folder hierarchy. Please run "echo fs.inotify.max_user_watches=100000 | sudo tee -a /etc/sysctl.conf; sudo sysctl -p" and restart Dropbox to fix the problem.`_**

You might receive this message if the hosts `fs.inotify.max_user_watches` is set too low. You can check the current host config by running `sysctl fs.inotify.max_user_watches` on debian based systems. If it's set too low, probably 8192 or similar, run the command listed in the error message to correct it

`echo fs.inotify.max_user_watches=100000 | sudo tee -a /etc/sysctl.conf; sudo sysctl -p" and restart Dropbox to fix the problem.`

[Dropbox fs.inotify error - StackOverflow](https://stackoverflow.com/a/35948887)