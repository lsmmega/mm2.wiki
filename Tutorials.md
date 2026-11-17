Notice: 
Please these steps before use any tutorials because all of unused data is used for unmodified correction.

1.Search and remove all of `usused` files and delete `.INCLUDE "unused"` line in ASM files.

Example:

Remove `unused_23f10.asm`.

The first step search `unused_23f10.asm` files then remove it.

The second step delete `.INCLUDE `unused_23f10.asm` line in ASM files.

Remove [unused/unused_23f10.asm](https://github.com/lsmmega/mm2/blob/master/unused/unused_23f10.asm):
```diff
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $00, $00, $00, $00, $00, $00, $00, $00
-	.BYTE $78, $EE, $E1, $BF, $FF, $FF, $FF, $FF
-	.BYTE $FF, $FF, $FF, $FF, $FF, $FF, $FF, $FF
-	.BYTE $FF, $FF, $FF, $FF, $FF, $FF, $FF, $FF
-	.BYTE $FF, $FF, $00, $00, $E0, $BF, $E0, $BF
```

Edit [miscellaneous.asm](https://github.com/lsmmega/mm2/blob/master/miscellaneous.asm):
```diff
-.INCLUDE "unused/unused_23f10.asm"
```

2.Edit [mm2.cfg](https://github.com/lsmmega/mm2/blob/master/mm2.cfg) `MEMORY`.

Search and remove `unused` files, run `make` and build, the ROM size and address won't be corrected. Because ld65 isn't fill data automatically in general. So this step fix it and fill data automatically.

Example:

Remove [unused/unused_23f10.asm](https://github.com/lsmmega/mm2/blob/master/unused/unused_23f10.asm) and fill data automatically.

[miscellaneous.asm](https://github.com/lsmmega/mm2/blob/master/miscellaneous.asm):
```diff
.SEGMENT "BANK08"
...
-.INCLUDE "unused/unused_23f10.asm"
...
```

Well [unused/unused_23f10.asm](https://github.com/lsmmega/mm2/blob/master/unused/unused_23f10.asm) has been removed, this file in `.SEGMENT "BANK08"`, so go to [mm2.cfg](https://github.com/lsmmega/mm2/blob/master/mm2.cfg) find and edit it to `fill = yes`:

```diff
MEMORY {
	ROMH:  start = $0,    size = $10,   fill = yes;
	ROM00: start = $8000, size = $4000, bank = $00;
	ROM01: start = $8000, size = $4000, bank = $01;
	ROM02: start = $8000, size = $4000, bank = $02;
	ROM03: start = $8000, size = $4000, bank = $03;
	ROM04: start = $8000, size = $4000, bank = $04;
	ROM05: start = $8000, size = $4000, bank = $05;
	ROM06: start = $8000, size = $4000, bank = $06;
	ROM07: start = $8000, size = $4000, bank = $07;
-	ROM08: start = $8000, size = $4000, bank = $08;
+	ROM08: start = $8000, size = $4000, bank = $08, fill = yes;
	ROM09: start = $8000, size = $4000, bank = $09;
	ROM0A: start = $8000, size = $4000, bank = $0A;
	ROM0B: start = $8000, size = $4000, bank = $0B;
	ROM0C: start = $8000, size = $4000, bank = $0C;
	ROM0D: start = $8000, size = $4000, bank = $0D;
	ROM0E: start = $8000, size = $4000, bank = $0E;
	ROM0F: start = $C000, size = $4000, bank = $0F;
}
```

```diff
 this is some code
-delete red - lines
+add green + lines
```
- [Improve sprites animation](https://github.com/lsmmega/mm2/wiki/Improve-sprites-animation)