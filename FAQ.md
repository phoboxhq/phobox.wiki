# How can I reset the password, because I forgot it?
There is a simple solution. You have to go into your home directory on the phobox machine. There is a file called '.phobox.props'. Maybe you can't see it, because it is a hidden file on linux, so you have to research for showing up hidden files in you file explorer. If you see the file open it up with a texteditor and delete the line with 'passwords=...' and 'users=...'. At least you have to restart phobox and the password access is disabled.

In the phobox settings you can set up a new password.