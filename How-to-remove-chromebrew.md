You can simply run:

`rm -rf /usr/local/*`

If you have Crouton installed and you want to restore your chroots, run this command afterwards:

```
sudo ln -s /mnt/stateful_partition/crouton/chroots /usr/local/
curl -L https://goo.gl/fd3zc | sudo bash /dev/stdin -b
```

Another way to do it, although more nuclear, is to [Powerwash](https://support.google.com/chromebook/answer/183084).

Always be sure to create a backup before using any of these methods.