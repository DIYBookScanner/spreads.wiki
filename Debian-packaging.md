### Python-usb 1.0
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
* quisk: exotic sound related usb hardware (popcon inst: 121, rank 25252)
* pymissile: Marks and Spencer usb toy missile control (popcon inst: 30, rank 46195)
* python-yubico: yubikey control (popcon inst: 30, rank 41165)
* python-nxt: lego nxt control (popcon inst:n/a, rank n/a)
* python-expeyes: Expeyes box control Indian scientific experiments (popcon inst: n/a)