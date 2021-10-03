Q: How can I fix `/usr/local/bin/crew:1111:in `push_dependencies': undefined method `is_binary?' for nil:NilClass (NoMethodError)`?

A: Make sure all `depends_on` lines in the package refer to actual packages.
***
Q: How can I fix `env: 'ruby': Too many levels of symbolic links`?

A: Edit `~/.bashrc`, find the `export PATH=...` line and move `$HOME/.nodebrew/current/bin` to the end of the path.  Don't forget to `source ~/.bashrc` afterwards.
***
Q: What can I do to fix `sh: warning: setlocale: LC_ALL: cannot change locale (en_US.utf8)`?

A: Add the following to `~/.bashrc`:
```
export LANG=en_US.UTF-8
export LANGUAGE=en_US.UTF-8
```
Then execute `source ~/.bashrc`.
***
Q: What can I do if curl is unable to get a local issuer certificate?
```
$ curl -L https://www.php.net/distributions/php-8.0.2.tar.xz
curl: (60) SSL certificate problem: unable to get local issuer certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
```
A: Add the following to your `~/.bashrc`:
```
export SSL_CERT_DIR=/usr/local/etc/ssl/certs
export CURLOPT_CAPATH=/usr/local/etc/ssl/certs
```
Then execute `source ~/.bashrc`.
***
Q: What can I do if the wget certificate is not trusted?
```
$ wget https://www.php.net/distributions/php-8.0.2.tar.xz
--2021-02-28 03:53:25--  https://www.php.net/distributions/php-8.0.2.tar.xz
Resolving www.php.net (www.php.net)... 185.85.0.29, 2a02:cb40:200::1ad
Connecting to www.php.net (www.php.net)|185.85.0.29|:443... connected.
ERROR: The certificate of ‘www.php.net’ is not trusted.
ERROR: The certificate of ‘www.php.net’ doesn't have a known issuer.
```
A: Add the following to `~/.wgetrc`:
```
ca_certificate=/usr/local/etc/ssl/certs/ca-certificates.crt
```
***
Q: A message from a package I just installed scrolled past the screen.  What can I do?

A: Run `crew postinstall <package>` to see the message.
***
Q: How do I display the current Git branch I'm working on in my command prompt?

A: Put these lines in your `~/.bashrc`:
```
if [ -f /usr/local/share/git-completion/git-prompt.sh ]; then
  source /usr/local/share/git-completion/git-prompt.sh
  export PROMPT_COMMAND='__git_ps1 "\[\033[01;32m\]\u@\h\[\033[01;34m\] \w\[\033[01;31m\]" "\[\033[01;34m\] \\\$\[\033[00m\] "'
fi
```
***
Q: How can I clean my system and free up disk space from the command line?

A: `crew install bleachbit && bleachbit -c $(bleachbit -l | xargs)`
***
Q: How can I fix `<package> could be updated from 7.0p5-1 to <version>`?

A: `crew remove readline7 && crew reinstall readline`
***
Q: What can I do about missing icons in gimp?

A:
1. Launch gimp
2. From the main menu, select Edit > Preferences (you may need to scroll past the bottom to see using the arrow button)
3. Under Interface, click Icon Theme
4. From the Icon Theme selections on the right, click Legacy
5. Click OK
***

Q: How can I test packages?

A: See [Testing procecure](https://github.com/skycocker/chromebrew/wiki/Testing-procedure).
***

Q: How can I fix the following error?
```
curl: error while loading shared libraries: libmetalink.so.3: cannot open shared object file: No such file or directory
```

A: `crew reinstall curl`
***

Q: How can I fix the following error?
```
gtk3 failed to install: `update-mime-database /usr/local/share/mime` exited with 127
```

A: `crew install shared_mime_info`
***

Q: `tlmgr` gives this error:
```
tlmgr: Remote repository is newer than local (2017 < 2018).
```
 What can I do?

A: You have to update Texlive to a newer version.
Run `sudo mount -o remount,rw,exec /tmp`, and then follow the instructions from this link:

https://www.tug.org/texlive/upgrade.html
***

Q: Code crashes when I try to open a folder through the dialog button.
 What can I do?

A: GSettings schemas have to be compiled and installed.
Run this command to do so:

```
glib-compile-schemas /usr/local/share/glib-2.0/schemas
```
***

Q: I'm having issues generating diagrams with `plantuml` and `graphviz`.
 What can I do?

A: `dot`'s plugins need to be configured using `dot -c` before using these programs.
***

Q: I don't see any extension in `code`'s Marketplace.
 What can I do?

A: The Marketplace must be activated by hand by adding the following information to `/usr/local/share/code/resources/app/product.json`:

```
"extensionsGallery": {
    "serviceUrl": "https://marketplace.visualstudio.com/_apis/public/gallery",
    "cacheUrl": "https://vscode.blob.core.windows.net/gallery/index",
    "itemUrl": "https://marketplace.visualstudio.com/items"
}
```

***

Q: I'm having troubles with font size in apps depending on GTK2. What can I do?

A: Packages like `gimp` and `sublime_text` still depend on GTK2. This leads to huge font size that cannot be solved by setting the `SCALE` environment variable. The solution is to create a `~/.gtkrc-2.0` file containing a default fixed font size. To do that, run this:

```
echo 'gtk-font-name="sans-serif 6"' > ~/.gtkrc-2.0
```
***
Q: Where can I find more information about configuring GTK?

A: More info can be found [here](https://wiki.archlinux.org/index.php/GTK#Configuration).
***

Q: I'm having trouble upgrading to the new `gcc8` package. What can I do?

A: It's a complex procedure, but this should work:

```
crew remove gcc8 gcc7
wget -O- https://dl.bintray.com/chromebrew/chromebrew/gcc8-8.2.0-chromeos-$(uname -m | sed 's,aarch64,armv7l,').tar.xz | tar xpJ -C /
crew install gcc8
```
***

Q: How do I change my default linker?

A: To change your default linker, run:
```
$ crew install ld_default
$ ld_default
```
and follow the instructions from there.

***

Q: I cannot run a compiled program in my Downloads folder. What is wrong?

A: Since Chrome OS mounts the ~/ folder without the exec permission, you will have to
 remount as exec on every boot (or have these lines in your ~/.bashrc). Since Chrome OS uses
 eCryptFS for the filesystem, we have to "map" the folder over the folder. I know, I know, it's weird. 

```
sudo mount -o bind ~/Downloads ~/Downloads
sudo mount -o remount,rw,exec ~/Downloads
```

OR you can symlink the Downloads folder over /usr/local/Downloads, which has exec permissions on boot. 
```
$ cp -a ~/Downloads /usr/local/
$ rm -rf ~/Downloads
$ ln -s /usr/local/Downloads ~/Downloads
```

OR you can remount the entire home folder as exec, which covers more area, like ~/bin, ~/usr/bin,
 etc. Since Chrome OS uses eCryptFS for the filesystem, we have to use the `-i` option to NOT
 call the mount helper. Odd how this stuff works, isn't it?
```
sudo mount -o remount,rw -io exec ~/
```

***

Q: I cannot execute man commands and receive an error as follows:
```
$ man gzip
man: can't execute /usr/bin/less: No such file or directory
```
How can I fix this issue?

A:
```
echo 'export PAGER=less' >> ~/.bashrc && source ~/.bashrc
```
OR
```
echo 'export PAGER=most' >> ~/.bashrc && source ~/.bashrc
```

***

Q: How do I display the Chrome OS version from the shell?

A: `crew install lsb_release` and then enter `lsb_release -a`.  Alternatively, you could enter `cat /etc/lsb-release`.  
 If you only want the major release, type `crew const CHROMEOS_RELEASE`. For more information about the device, the 
 native command `crossystem --all` can be run. This will provide the version along with much more information like 
 firmware status and boot modes.

***

Q: How do I find my hardware specs?

A: `crew install lshw` and then enter `sudo lshw`. Many devices also have information about their hardware on the 
 [Chromium Developer Information for ChromeOS Devices wiki page](https://www.chromium.org/chromium-os/developer-information-for-chrome-os-devices).

***

Q: How do I display my architecture?

A: `arch` or `uname -m` or `crew const ARCH`.

***

Q: How do I install or update packages without getting prompted for dependencies?

A: `yes | crew install <package>` or `yes | crew upgrade`

***

Q: How do I get man pages working?

A: `crew install manpages` followed by `mandb -c`.  You will also need to set some environment variables
 as explained in blue text.

***

Q: What does `configure: error: C preprocessor "/lib/cpp" fails sanity check` mean?

A: `crew install buildessential` will solve your problem.

***

Q: How can I force update my Chromebook to the latest version?

A: See http://www.thegeekstuff.com/2017/08/chrome-os-update-to-latest-version/.

***

Q: How can I force update my Chromebook to the latest version in the stable channel via the command line?

A: `sudo update_engine_client --channel=stable-channel --update`

***

Q: Where can I find information about keyboard shortcuts?

A: See http://www.thegeekstuff.com/2016/04/chromebook-keyboard-shortcuts/.

***

Q: A Chromebrew package is not available for the software I need.  What can I do?

A: Before you attempt to add a new package, consider there are many apps installable via gem, npm, pip or composer. 
 A fairly comprehensive list of command-line apps can be found [here](https://stackify.com/top-command-line-tools/).

***

Q: I cannot enter Developer Mode on my Samsung Series 5 Chromebook.  What can I do?

A: See https://www.reddit.com/r/chromeos/comments/6imadh/cannot_enter_developer_mode_on_samsung_series_5/dlddr4r/.

***
Q: Can I run i386 (32-bit) applications on x86_64 (64-bit) Chrome OS?

A: Yes. You can install the 32-bit versions of various libraries & elf loader, using the libc6-i386 Debian package.
 You can set this up as follows:

```bash
wget https://deb.debian.org/debian/pool/main/g/glibc/libc6-i386_2.24-11+deb9u3_amd64.deb
mkdir libc6-i386
cd libc6-i386
ar x ../libc6-i386_2.24-11+deb9u3_amd64.deb
tar xpf data.tar.xz
cp -a lib32/* /usr/local/lib/
cp -a usr/lib32/* /usr/local/lib/
cd ..
rm -rf libc6-i386
rm libc6-i386_2.24-11+deb9u3_amd64.deb
echo "alias linux32='/usr/local/lib/ld-linux.so.2 --library-path /usr/local/lib'" >> ~/.bashrc
source ~/.bashrc
```

Following this you can run 32-bit binaries with the `linux32` command, e.g.

```bash
$ linux32 ${BINARY}
```

You may need to install other libraries to get more complex applications to work.

***

Q: I get `No such file or directory` when trying to run a binary

A: One possibility is the binary is incorrect architecture, e.g. 32-bit on 64-bit OS. See above question.

***

Q: I encountered the following error while attempting to execute baobab?  How do I fix?
```
(baobab:11382): GLib-GIO-ERROR **: 20:42:33.680: Settings schema 'org.gnome.baobab.preferences' is not installed
Trace/breakpoint trap (core dumped)
```
A: crew reinstall gsettings_desktop_schemas && crew postinstall baobab

***

Q: Why doesn't skycocker commit to this anymore?

A: When I was creating chromebrew I was around 15-16 years old and happy to spend day and night on working on open source stuff. It gave my life a lot of sense. Today I’m a bit older and I spend a lot of time on work, helping my friends who want to be developers start, I also have a bit of a personal life. While I still create some open source projects from time to time (whenever something is clearly missing), I’m not really able to catch up with all the issues that are here, all the changes that are happening and so on. I’m super happy people are using and contributing to chromebrew, but it is a free, open source project.