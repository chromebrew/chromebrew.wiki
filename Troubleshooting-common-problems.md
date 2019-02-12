## Troubles with font size in apps depending on GTK2

Packages like Gimp or Sublime_text still depend on GTK2. This leads to huge font size that cannot be solved by SCALE variable. A solution is to create a `.gtkrc-2.0` file containing a default fixed font size such as :

```echo 'gtk-font-name="sans-serif 6"' > ~/.gtkrc-2.0```


## Checksum mismatch. :/ Try again.

One of the most common errors is when your "package" or "formulas" that tell crew where to find what you're trying to install is not up to date.

A common error is ```Checksum mismatch. :/ Try again.```

Usually it means that the line above shows it had trouble downloading the package you are trying to install.

One of the easiest ways to fix this is simply to type:

`crew update`

## I'm getting `Permission Denied` when working inside my home folder.
The eCryptFS is a whole-filesystem encryption solution. It secures files, along with file metadata, for total security. The mount command for adding the ability to execute files from within an eCryptFS is `sudo mount -o remount,rw -io exec $ECRYPTFS_ROOT`
Here is a sentence explaining the need for the 'i' option:
```
-i, --internal-only
Don't call the /sbin/mount.<filesystem> helper even if it exists.
```
The reason for this is that `/sbin/mount` cannot mount eCryptFS filesystems, only `/usr/sbin/mount-encrypted` can.

To fix this issue, try this:
```
echo '# Remount ~/ as exec' >> ~/.bashrc
echo 'sudo mount -o remount,rw -io exec ~' >> ~/.bashrc
```

## It's not upgrading
Another common mistake is not understanding the difference between update and upgrade (read that again if you think I typed the same word twice).

`crew update` 

This command will update all the information about where crew gets the packages. 
*NOTE:* You are not _UPGRADING_ any of the packages. If there's a new version of ruby, you didn't just upgrade it. _BUT_ you can now run:

`crew upgrade ruby`

and you'll get a new version of ruby if the "update" got you a new "formula". Try it now and see.

## If none of this helps:

[Search the issues](https://github.com/skycocker/chromebrew/issues/) for the package name you are having trouble with. If nothing is found or none of the fixes work, [submit an issue](https://github.com/skycocker/chromebrew/issues/new) stating the package name and the error along with your Chromebook model and Chrome OS version.