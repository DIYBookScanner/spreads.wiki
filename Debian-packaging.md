* chdkcamera depends on pyusb 1.0b 
* debian has .4.3 in sid
* Let's check the reverse dependencies for pyusb:
<pre>
$ apt-cache rdepends python-usb
python-usb
Reverse Depends:
  python-usb:i386
  quisk
  python-yubico
  pymissile
  python-nxt
  python-expeyes
</pre>