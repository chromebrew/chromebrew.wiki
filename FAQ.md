Q: I'm getting segfaults while running commands.  What can I do?

A: If your Chrome OS version is 67 or above, you likely have the `glibc223` package installed.  To fix, type the following:
```
$ sudo rm -rf /usr/local
$ curl -Ls git.io/vddgY | bash
```
You may get an error `rm: cannot remove '/usr/local': Read-only file system` but that is fine.  Another elegant, although more nuclear, option is to powerwash and then reinstall crew via `curl -Ls git.io/vddgY | bash`.
***
Q: I'm getting segfaults but I don't want to wipe out the entire /usr/local directory because I have a chroot there (eg. Crouton) and I don't want to lose it.  What can I do?

A: Execute the following:
```
$ cd /usr/local/lib (cd /usr/local/lib64 if your architecture is x86_64)
$ rm ld-2.23.so libanl-2.23.so libBrokenLocale-2.23.so libc-2.23.so libcidn-2.23.so libcrypt-2.23.so libdl-2.23.so libm-2.23.so libnsl-2.23.so libnss_compat-2.23.so libnss_db-2.23.so libnss_dns-2.23.so libnss_files-2.23.so libnss_hesiod-2.23.so libnss_nis-2.23.so libnss_nisplus-2.23.so libpthread-2.23.so libresolv-2.23.so librt-2.23.so libutil-2.23.so
$ crew remove glibc223
$ crew update
$ crew upgrade
```
***
Q: How do I change my default linker?

A: To change your default linker, run:
```
$ crew install ld_default
```
and follow the instructions from there.

***
Q: Crouton fails to install after installing the `dpkg` package. What do I do?

A: Installing Crouton alongside Chromebrew can cause many bugs, including Crouton trying
 to use the Chromebrew-provided `dpkg`, which will not work. You can remove the `dpkg` package and install
 Crouton, however doing so is unsupported. Proceed at your own risk. For more information, please see #2794.
***
Q: I cannot run a compiled program in my Downloads folder, what is wrong?

A: Since Chrome OS mounts the ~/ folder without the exec permission, you will have to remount as exec on every boot (or have these lines in your ~/.bashrc). Since Chrome OS uses eCryptFS for the filesystem, we have to "map" the folder over the folder. I know, I know, it's weird. 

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

OR you can remount the entire home folder as exec, which covers more area, like ~/bin, ~/usr/bin, etc. Since Chrome OS uses eCryptFS for the filesystem, we have to use the `-i` option to NOT call the mount helper. Odd how this stuff works, isn't it?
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
echo 'export PAGER=/usr/local/bin/less' >> ~/.bashrc && source ~/.bashrc
```
-- OR --
```
echo 'export PAGER=/usr/local/bin/most' >> ~/.bashrc && source ~/.bashrc
```
***
Q: How do I display the Chrome OS version from the shell?

A: `crew install lsb_release` and then enter `lsb_release -a`.  Alternatively, you could enter `cat /etc/lsb-release`.  If you only want the major release, type `crew const CHROMEOS_RELEASE`. For more information about the device, the native command `crossystem --all` can be run. This will provide the version along with much more information like firmware status and boot modes.
***
Q: How do I find my hardware specs?

A: `crew install lshw` and then enter `sudo lshw`. Many devices also have information about their hardware on the [Chromium Developer Information for ChromeOS Devices wiki page](https://www.chromium.org/chromium-os/developer-information-for-chrome-os-devices).
***
Q: How do I display my architecture?

A: `uname -m` or `crew const ARCH`.
***
Q: How do I install or update packages without getting prompted for dependencies?

A: `yes | crew install <package>` or `yes | crew upgrade`
***
Q: How do I get man pages working?

A: `crew install manpages` followed by `mandb -c`.  You will also need to set some environment variables as explained in blue text.
***
Q: What does `configure: error: C preprocessor "/lib/cpp" fails sanity check` mean?

A: `crew install buildessential` will solve your problem.
***
Q: How can I force update my Chromebook to the latest version?

A: See http://www.thegeekstuff.com/2017/08/chrome-os-update-to-latest-version/.
***
Q: How can I force update my Chromebook to the latest version in any channel via the command line?

A: `sudo update_engine_client --channel=<name>-channel --update` where &lt;name&gt; is stable, beta, dev or canary.
***
Q: Where can I find information about keyboard shortcuts?

A: See http://www.thegeekstuff.com/2016/04/chromebook-keyboard-shortcuts/.
***
Q: A Chromebrew package is not available for the software I need.  What can I do?

A: Before you attempt to add a new package, consider there are many apps installable via gem, npm, pip or composer.  A fairly comprehensive list of command-line apps can be found [here](https://stackify.com/top-command-line-tools/).
***
Q: I cannot enter Developer Mode on my Samsung Series 5 Chromebook.  What can I do?

A: See https://www.reddit.com/r/chromeos/comments/6imadh/cannot_enter_developer_mode_on_samsung_series_5/dlddr4r/.
***
Q: Can I run i386 (32-bit) applications on x86_64 (64-bit) Chrome OS?

A: Yes. You can install the 32-bit versions of various libraries & elf loader, using the libc6-i386 Debian package. You can set this up as follows:

```bash
wget https://deb.debian.org/debian/pool/main/g/glibc/libc6-i386_2.24-11+deb9u3_amd64.deb          # download pkg
mkdir libc6-i386
cd libc6-i386
ar x ../libc6-i386_2.24-11+deb9u3_i386.deb                                                      # unpack pkg
tar xpf data.tar.xz
cp -a lib32/* /usr/local/lib/
cp -a usr/lib32/* /usr/local/lib/                                                               # copy to lib dir
cd ..                                                                                          # clean up
rm -rf libc6-i386
rm libc6-i386_2.24-11+deb9u3_amd64.deb
echo "alias linux32='/usr/local/lib/ld-linux.so.2 --library-path /usr/local/lib'" >> ~/.bashrc     # alias for loading
source ~/.bashrc                                                                                # load alias
```

Following this you can run 32-bit binaries with the `linux32` alias e.g.

```bash
$ linux32 {BINARY}
```
***
Q: I get `No such file or directory` when trying to run a binary

A: One possibility is the binary is incorrect architecture, e.g. 32-bit on 64-bit OS. See above question.