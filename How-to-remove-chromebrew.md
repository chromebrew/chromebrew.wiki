You can simply run:

```shell
rm -rf /usr/local/*
/usr/local/bin/sed -e '/source.*profile/d' \
        -e '/# DO NOT DELETE THIS LINE/d' \
        -e '/# See .*profile for further details/d' -i ~/.bashrc
```

If you have Crouton installed and you want to restore your chroots, run this command afterwards:

```
ln -s /mnt/stateful_partition/crouton/chroots /usr/local/
curl -L https://goo.gl/fd3zc | sudo bash
```

Another way to do it, although more nuclear, is to [Powerwash](https://support.google.com/chromebook/answer/183084).

Always be sure to create a backup before using any of these methods.