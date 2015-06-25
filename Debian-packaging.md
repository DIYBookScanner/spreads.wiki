## Python packaging in Debian
* https://wiki.debian.org/Teams/PythonModulesTeam
* https://wiki.debian.org/Teams/PythonAppsPackagingTeam
* http://python-modules.alioth.debian.org/python-modules-policy.html
* http://python-apps.alioth.debian.org/policy.html

## Dependency tree for spreads

* colorama >= 0.2.4 :white_check_mark:
* PyYAML >= 3.10 :white_check_mark:
* futures >= 2.1 :white_check_mark:
* blinker >= 1.3 :white_check_mark:
* roman >= 2.0.0 :white_check_mark:
* psutil >= 2.0.0 :white_check_mark:
* isbnlib >= 3.3.8 https://github.com/xlcnd/isbnlib :ballot_box_with_check:
* enum34 >= 1.0.3 :white_check_mark:
* pathlib >= 1.0.1 :white_check_mark:
* jpegtran-cffi >= 0.4 https://github.com/jbaiter/jpegtran-cffi :ballot_box_with_check:
 - cffi :white_check_mark:
 - libjpeg > 8 :white_check_mark:
* chdkptp.py >= 0.1.3 https://github.com/jbaiter/chdkptp.py
 - lua5.2 :white_check_mark:
 - libusb :white_check_mark:
 - lupa https://github.com/scoder/lupa
 - chdkptp https://github.com/svn2github/chdkptp (patched!)
   + IUP http://www.tecgraf.puc-rio.br/iup/ (patched-out)
   + CD http://www.tecgraf.puc-rio.br/cd/  (patched-out)
* gphoto2-cffi >= 0.2 https://github.com/jbaiter/gphoto2-cffi :ballot_box_with_check:
 - python-cffi > 0.8 :white_check_mark:
 - python-enum34 > 1.0.1 :white_check_mark:
* PySide >= 1.2.1 :white_check_mark:
* hidapi-cffi >= 0.1 https://github.com/jbaiter/hidapi-cffi :ballot_box_with_check:
 - libhidapi-libusb0 :white_check_mark:
* Flask >= 0.10.1 :white_check_mark:
* requests >= 2.2.0 :white_check_mark:
* zipstream >= 1.0.2 :ballot_box_with_check:
* tornado >= 4.0 :white_check_mark:
* Wand >= 0.3.5 :white_check_mark:
* ScanTailor-enhanced http://sourceforge.net/p/scantailor/code/ci/enhanced/tree/
* pdfbeads https://github.com/ifad/pdfbeads
 - ruby :white_check_mark:
 - jbig2enc
 - ruby-rmagic :white_check_mark:
 - ruby-nokogiri :white_check_mark:
* djvubind :white_check_mark:

Legend:
* :white_check_mark: - already was packaged
* :ballot_box_with_check: - packaged
* :soon: - to do before first Spreads release can be packaged

## Problematic packages

### Python-usb 1.0
* chdkcamera depends on pyusb 1.0b 
* debian has pyusb [0.4.3](https://packages.debian.org/search?keywords=python-usb&searchon=names&suite=all&section=all) in sid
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
* quisk: exotic sound related usb hardware (popcon inst: 121, rank 25252, maintainer: "1.0b would be better for us")
* pymissile: Marks and Spencer usb toy missile control (popcon inst: 30, rank 46195, emailed maintainer)
* python-yubico: yubikey control (popcon inst: 30, rank 41165, maintainer: "1.0b would be better for us")
* python-nxt: lego nxt control (popcon inst:n/a, rank n/a, maintainer: "ok with experimental so I can test python-nxt with a pyusb 1.0 patch")
* python-expeyes: Expeyes box control Indian scientific experiments (popcon inst: n/a, maintainer: "please upload 1.0 to experimental or if not possible to mentors.debian.net so I can test")
* There is now a pyusb 1.0 in experimental

### jbig2enc
* potential patent issues in the US according to ftpmaster
* https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=512518
* jbig1 expired already - https://github.com/agl/jbig2enc/blob/master/doc/PATENTS and http://www.cl.cam.ac.uk/~mgk25/jbigkit/patents/
* jbig2 expiration also clear: spec from 1999, Korean patent from 1997 referenced in spec - patent application 10-1997-0068093 (10-97-068093), granted in 2001 as 10-0312810-0000, expired in 2004. 10. 13 due to "Non-payment of Registration Fee"

### pdfbeads
* pdfbeads does the pdf generation and ocr layer integration
* https://github.com/ifad/pdfbeads/blob/master/bin/pdfbeads#L98-L105 : it compresses using jbig2enc by default, with ccitt g4 compression as a fallback
* g4 might be our only option to get this into debian if the patent is still actively enforced
* patch in a warning about missing jbig2enc? that might be a good hint, and is easily feasible. See https://github.com/DIYBookScanner/spreads/issues/145#issuecomment-58624657 .