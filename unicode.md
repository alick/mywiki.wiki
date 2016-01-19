# Unicode clarification

## Basics

Range: 0x000000–0x10FFFF (0x110000 code points in total)

BMP (Basic Multilingual Plane): 0x0000–0xFFFF


## Encodings

* UTF-8 variable length encoding (1–4 bytes)
* UTF-16 **variable** length encoding (1–2 bytes), descendant of deprecated UCS-2. [Harmful?](http://programmers.stackexchange.com/questions/102205/should-utf-16-be-considered-harmful)
* UTF-32 constant length encoding (4 bytes)

### UTF-8 ###

[History of UTF-8](http://www.cl.cam.ac.uk/~mgk25/ucs/utf-8-history.txt)

Specification: [RFC2279](http://www.ietf.org/rfc/rfc2279.txt "UTF-8, a transformation format of ISO 10646")

## Emoji

E.g.: <span style="font-size: 300%">😷</span>

## Characters

- ☐ U+2610 BALLOT BOX
- ☑ U+2611 BALLOT BOX WITH CHECK
- ☒ U+2612 BALLOT BOX WITH X

My avatar: <span style="font-size: 3em">🈚</span> U+1F21A

## Puncations

- `·` U+00B7 MIDDLE DOT 用作中文的间隔号（外国人名等）

## Pinyin Tonic Marks

See [Test charts for tonal pinyin in Unicode Web pages][pinyin].

[pinyin]: http://www.pinyin.info/unicode/testpage.html

## Notes

A good reading material is Tom Christiansen's slides [gbu][gbu] at OSCON.

[gbu]: http://98.245.80.27/tcpc/OSCON2011/gbu.html "Unicode: Good, Bad, & Ugly"

