# Unicode clarification

## Basics

Range: 0x000000–0x10FFFF （共 0x110000 个）

其中，0x0000–0xFFFF 为基本平面(BMP)


## Encodings

* UTF-8，变长（1–4 个字节）
* UTF-16，**变长**（1–2 个字节），是已经废弃的 UCS-2 的后继（替代）。[是否有害？](http://programmers.stackexchange.com/questions/102205/should-utf-16-be-considered-harmful)
* UTF-32，定长编码

### UTF-8 ###

UTF-8 的历史参见 http://www.cl.cam.ac.uk/~mgk25/ucs/utf-8-history.txt 。

[RFC2279](http://www.ietf.org/rfc/rfc2279.txt "UTF-8, a transformation format of ISO 10646")

## Emoji

U+1F601 – U+1F640 (?)

E.g.: <span style="font-size: 300%">😷</span>

## Characters

- ☐ U+2610 BALLOT BOX
- ☑ U+2611 BALLOT BOX WITH CHECK
- ☒ U+2612 BALLOT BOX WITH X

## Puncations

- · U+00B7 MIDDLE DOT 用作中文的间隔号（外国人名等）

## Pinyin Tonic Marks

See [Test charts for tonal pinyin in Unicode Web pages][pinyin].

[pinyin]: http://www.pinyin.info/unicode/testpage.html

## Notes

A good reading material is Tom Christiansen's slides [gbu][gbu] at OSCON.

[gbu]: http://98.245.80.27/tcpc/OSCON2011/gbu.html "Unicode: Good, Bad, & Ugly"

