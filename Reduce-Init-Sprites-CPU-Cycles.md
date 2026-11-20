Every Mega Man Classical series has high init sprites CPU cycles usage, so this tutorial reduce it a lot.

Edit [home/init_sprites.asm](https://github.com/lsmmega/mm2/blob/master/home/init_sprites.asm):

```diff
_init_sprites:
-	LDA #$F8
-	LDX #$00
-
-@loop:
-	STA oam_hi_addr << 8, X
-	INX
-	BNE @loop
+	STA oam_hi_addr << 8
+	STA oam_hi_addr << 8 + $04
+	STA oam_hi_addr << 8 + $08
+	STA oam_hi_addr << 8 + $0C
+	STA oam_hi_addr << 8 + $10
+	STA oam_hi_addr << 8 + $14
+	STA oam_hi_addr << 8 + $18
+	STA oam_hi_addr << 8 + $1C
+	STA oam_hi_addr << 8 + $20
+	STA oam_hi_addr << 8 + $24
+	STA oam_hi_addr << 8 + $28
+	STA oam_hi_addr << 8 + $2C
+	STA oam_hi_addr << 8 + $30
+	STA oam_hi_addr << 8 + $34
+	STA oam_hi_addr << 8 + $38
+	STA oam_hi_addr << 8 + $3C
+	STA oam_hi_addr << 8 + $40
+	STA oam_hi_addr << 8 + $44
+	STA oam_hi_addr << 8 + $48
+	STA oam_hi_addr << 8 + $4C
+	STA oam_hi_addr << 8 + $50
+	STA oam_hi_addr << 8 + $54
+	STA oam_hi_addr << 8 + $58
+	STA oam_hi_addr << 8 + $5C
+	STA oam_hi_addr << 8 + $60
+	STA oam_hi_addr << 8 + $64
+	STA oam_hi_addr << 8 + $68
+	STA oam_hi_addr << 8 + $6C
+	STA oam_hi_addr << 8 + $70
+	STA oam_hi_addr << 8 + $74
+	STA oam_hi_addr << 8 + $78
+	STA oam_hi_addr << 8 + $7C
+	STA oam_hi_addr << 8 + $80
+	STA oam_hi_addr << 8 + $84
+	STA oam_hi_addr << 8 + $88
+	STA oam_hi_addr << 8 + $8C
+	STA oam_hi_addr << 8 + $90
+	STA oam_hi_addr << 8 + $94
+	STA oam_hi_addr << 8 + $98
+	STA oam_hi_addr << 8 + $9C
+	STA oam_hi_addr << 8 + $A0
+	STA oam_hi_addr << 8 + $A4
+	STA oam_hi_addr << 8 + $A8
+	STA oam_hi_addr << 8 + $AC
+	STA oam_hi_addr << 8 + $B0
+	STA oam_hi_addr << 8 + $B4
+	STA oam_hi_addr << 8 + $B8
+	STA oam_hi_addr << 8 + $BC
+	STA oam_hi_addr << 8 + $C0
+	STA oam_hi_addr << 8 + $C4
+	STA oam_hi_addr << 8 + $C8
+	STA oam_hi_addr << 8 + $CC
+	STA oam_hi_addr << 8 + $D0
+	STA oam_hi_addr << 8 + $D4
+	STA oam_hi_addr << 8 + $D8
+	STA oam_hi_addr << 8 + $DC
+	STA oam_hi_addr << 8 + $E0
+	STA oam_hi_addr << 8 + $E4
+	STA oam_hi_addr << 8 + $E8
+	STA oam_hi_addr << 8 + $EC
+	STA oam_hi_addr << 8 + $F0
+	STA oam_hi_addr << 8 + $F4
+	STA oam_hi_addr << 8 + $F8
+	STA oam_hi_addr << 8 + $FC
	RTS
```

Bank $0D's [init_miscellaneous_sprites.asm](https://github.com/lsmmega/mm2/blob/master/engine/init_miscellaneous_sprites.asm) is same as the [home/init_sprites.asm](https://github.com/lsmmega/mm2/blob/master/home/init_sprites.asm) code, so could be deleted safety.

Delete [init_miscellaneous_sprites.asm](https://github.com/lsmmega/mm2/blob/master/engine/init_miscellaneous_sprites.asm):
```diff
-_init_miscellaneous_sprites:
-	LDX #$00
-	LDA #$F8
-
-@loop:
-	STA oam_hi_addr << 8, X
-	INX
-	BNE @loop
-	RTS
```

Well the reduce CPU cycles code has been done, but remember we have been removed repeated code with different label, so the next one we should replace all of label `_init_miscellaneous_sprites` to `_init_sprites` in ASM files.

Edit [engine/ending.asm](https://github.com/lsmmega/mm2/blob/master/engine/ending.asm):
```diff
_ending:
...
@loop_1:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
@loop_5:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
```
Edit [engine/password.asm](https://github.com/lsmmega/mm2/blob/master/engine/password.asm):
```diff
_password:
...
@password:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
@loop_8:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
@loop_10:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
```
Edit [engine/run_ending.asm](https://github.com/lsmmega/mm2/blob/master/engine/run_ending.asm):
```diff
_run_ending:
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
```
Edit [engine/stage_select.asm](https://github.com/lsmmega/mm2/blob/master/engine/stage_select.asm):
```diff
_stage_select:
...
@not_clear:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
@loop_11:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
@loop_12:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
@next_3:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
@loop_14:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
@4_frames_2:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
@loop_16:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
```
Edit [engine/intro.asm](https://github.com/lsmmega/mm2/blob/master/engine/intro.asm):
```diff
_intro:
...
@loop_3:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
@loop_9:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
```
Edit [engine/init_password_screen.asm](https://github.com/lsmmega/mm2/blob/master/engine/init_password_screen.asm):
```diff
_init_password_screen:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
```
Edit [engine/draw_intro_oam.asm](https://github.com/lsmmega/mm2/blob/master/engine/draw_intro_oam.asm):
```diff
_draw_intro_oam:
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
```
Edit [engine/wily_castle.asm](https://github.com/lsmmega/mm2/blob/master/engine/wily_castle.asm):
```diff
_wily_castle:
...
@loop_3:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
@not_full:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
@on_right_1:
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
@run_ufo_oam_frameset:
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
@loop_10:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
@on_left_2:
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
@loop_11:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
_run_draw_ufo:
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
_draw_wily_castle_map:
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
_wily_castle_fade_out:
...
@loop_4:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
```
Edit [engine/get_weapon_item.asm](https://github.com/lsmmega/mm2/blob/master/engine/get_weapon_item.asm):
```diff
_get_weapon_item:
...
@loop_1:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
@8_frames:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
```
Edit [engine/show_password.asm](https://github.com/lsmmega/mm2/blob/master/engine/show_password.asm):
```diff
_show_password:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
@8_frames:
...
-	JSR _init_miscellaneous_sprites
+	JSR _init_sprites
...
```