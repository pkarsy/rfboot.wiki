Rfboot is Licensed under GPLv3 and this is compatible with the CC1101 panStamp library witch is LGPLv3

This is a topic I don't feel confident with. The following
notes are not modifications to the rfboot license, but a summary of what I understand,
with the hope that someone with more knowledge will help me correct any misunderstandings

If I understand correctly :

- If you do any modifications to the code and you want to distribute them, you have
to use the same license.

- if you want to use rfboot in a commercial product, giving the customers
the opportunity to upload code wirelesly, it is OK but if you modified
the bootloader, you need to give back under GPLv3 the modifications / improvements
Probably this is a duplicate of the above

- If you want to use rfboot to upload a proprietary/closed source application,
it should be OK, because the application (ie the Arduino sketch) and the bootloader
use different source codes. 

It should be obvious but to be really sure: channel, syncword, XTEA key are just numbers.
They are not modifications to the code, and you don't publish them

Generally, I will be glad if you want to offer corrections or improvements to the code/documentation
