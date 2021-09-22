You can simply run:

```bash
rm -rf /usr/local/* 2> /dev/null
"$(which sed)" '/source.*profile/d; /# DO NOT DELETE THIS LINE/d; /# See .*profile for further details/d' ~/.bashrc > ~/.bashrc
```

If you have Crouton installed and you want to restore your chroots, run this command afterwards:

```bash
sudo ln -s /mnt/stateful_partition/crouton/chroots /usr/local/
curl -L https://goo.gl/fd3zc | sudo install -Dt /usr/local/bin/crouton /dev/stdin -m 0755
for chroot in "$(ls /mnt/stateful_partition/crouton/chroots/)"; do sudo crouton -n "${chroot}" -u; done
```

Another way to do it, although more nuclear, is to [Powerwash](https://support.google.com/chromebook/answer/183084).

Always be sure to create a backup before using any of these methods.