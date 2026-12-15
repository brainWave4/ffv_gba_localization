# How does Drawing Fonts Work?
To implement the mod, I need to know how the game works so that I can make the appropriate changes.

When it comes to changing font by language, there are the following to consider:
* Big Fonts for Dialogs
* Y/N Options and Gil Count
  * While they appear to reuse other fonts, they actually use seperate graphics.
* Small Fonts for Menu
* Selecting Letters for Naming Bartz
* "Miss" in Battle.
* Credit Fonts

However, in some cases, there are at least more than one way to draw each of them. This is because each instructions are contained within their own banks.

## Bank C0 - Field
### Big Fonts
Let `Dlg` be `CA/0000`, which lists all dialogs.

Big fonts are used for Dialogs.

#### C0/83AE Show Dialog Text
This address is called from various event commands as well as opening chests.

It jumps to subroutine `C0/8401` to get the pointer to dialog, then move on to the next point of address:

##### C0/83B1
Jumps to subroutine `C0/8F54`.

Next, it loads the value from address (`Dlg` + X) for comparison. Branches to `C0/83FA` if the value is zero.

Jump to `C0/8427` to load Dialog Text, then store value from `$06` to `$AB`.

##### C0/8363
Until `$AB` equals `#$40`, go to the following subroutines: `C0/8D3B`, `WaitVBlank`, `DrawPlayerSprite`, `DrawObjSprites` and finally, `DrawOverlaySprites`.

If `$B8` equals zero, go to the following subroutines: `C0/4AAD`, `C0/4AC1` (to wait for keypress) and `C0/4AAD`.

##### C0/83E6
Store Zero to `$B8` and increment `$A5`. Jump to `WaitVBlank`, `DrawPlayerSprite`, `DrawObjSprites`, then `DrawOverlaySprites`. If `$B3` is zero, then go back to `C0/83B1`.

##### C0/83FA
Jump to subroutine `C0/94A8`, then `WaitVBlank`.

Finally, Return from SubRoutine.

#### C0/8401 Get Pointer to Dialog
#### C0/8427 Loading Dialog Text

Store value from `$06` to `$AB`, and load a value to Accumulator (A) from address `Dlg`, relative to value in `$B1`, to be compared. Branch to `C0/8451` if value is `#$FF`, `C0/8508` if value is greater than or equals `#$CD`, or `C0/8451` if value is greater than or equals `#$20`.

Lengthen A, shift it left and transfer its value to X. Then use it to transfer value in (`DlgCmdTbl` + X) to `$23`.

#### C0/8451
Let `wDlgBuf` be `$19d3`.

Load `$AB` as a relative position, and store A to address (`wDlgBuf` + `$AB`). Increment `$AB` and move on to `C0/8508`.

#### C0/8F01 Load Fonts Character Graphics
Chain-called from Showing Dialog Text. It loads hiragana and katakana as well as kanji.

### Y/N Options
Drawing those options is instructed at `C0/8F78`.

Tileset for Y/N window is at `C0/90F7`.

### Gil Count
Showing Window for Gil Count is instructed at `C0/9133`.

## Bank C1 - Battle Graphics
### Big Fonts
The instruction for drawing large fonts is addressed at `C1/2971`. It is used for the upper dialog window, for scripted events or announcing attacks.

The source address is stored from `$BCA0` to `$B8`, while the destination address is stored from `$BCA2` to `$BA`.

For every byte of string (next is called in `C1/299A`), it is gotten from the address stored in `$B8` to be checked what kind of character it is. When the byte reads `#$20`, it has a special effect for the next byte. The loop ends when the byte reads `#$01` or `#$00`. Otherwise, draw kana.

#### C1/299A Get Next Byte

### Small Fonts
#### C1/2DAC Draw Small Text

Store `TileFlags` (2-bytes long) from `$BCA5` to `$BE`. Shift `$BCA4` left. Store source address from `$BCA0` to `$B8`, and destination address from `$BCA2` to `$BA`. Add `$BA` and `$BC4A` to `$BC` (the result is the difference in line width between kana line and dakuten line), and `$BB` and `#0` to `$BD`.

Load `#$0000` to Y.

##### C1/2DCF
Load from the address stored at `$B8` to the accumulator. If it's equals to zero, branch to [C1/2DE9](#c1/2de9). Else, branch to [C1/2DE0](#c1/2de0) if it's less than `#$20`.

Jump to subroutines [C1/2DEA to draw a character](#c12dea-draw-small-text-character), then [C1/299A to get next byte](#c1299a-get-next-byte).

And finally, loop back.

##### C1/2DE0
Jump to subroutines [C1/2F5D for decoding](#c12f5d-decode-small-text-escapes), then [C1/299A to get next byte](#c1299a-get-next-byte).

Afterwards, jump back to [C1/2DCF](#c12dcf) and continue the loop.

##### C1/2DE9
Return to Subroutine.

#### C1/2DEA Draw Small Text Character
Branch to [C1/2DFD](#c12dfd) if accumulator is less than `#$53`.

##### C1/2DEE No Dakutan
Store the value in accumulator (A) into address (Address stored in `$BC` + Y) and load `#$FF` to A.

##### C1/2DF2
Store the value in accumulator (A) into address (Address stored in `$BA` + Y) and increment Y. Load `TileFlags` from `$BE` to A, then store it in addresses (Address stored in `$BC` + Y) and (Address stored in `$BA` + Y). Increment Y again, and return to subroutine.

##### C1/2DFD
Branch to [C1/2E0B](#c12e0b) if accumulator (A) is less than `#$49`. Add `#$17` to A and store it to address (Address stored in `$BC` + Y). Load `#$52` to A for handakuten, and jump back to [C1/2DF2](#c12df2).

##### C1/2E0B
Add `#$40` to accumulator (A) and store the result in address (Address stored in `$BC` + Y). Load `#$51` to A for dakutan, and jump back to [C1/2DF2](#c12df2).

Overall, this function essentially sets **which tile to draw**.

#### C1/2F5D Decode Small Text Escapes

## Bank C2/A000 - Menu

### Small Fonts

#### C2/E59D Draw Text
Before this function is called, Text Length is stored into Accumulator (A), Source Bank into Data Bank (B), Source Address into Y (Indexes are 2-bytes) and Destination Address into X.

Push Data Bank Register to stack as well as Processor Status. Shorten A to 1-byte, and bring the high byte to A. Push A into stack and pull it to B. Exchange the high byte to A and push it to stack again.

And A with `#$7F` and store it to `$7B` (as length). Store zero to `$7C`. Pull from stack to A. Store zero in `$79` and `$7A`. And A with `#$80` and store it in `$7D`. Branch to [C2/E5B9](#c2e5b9) if minus. Else, Decrement `$7A` first.

##### C2/E5B9
Shorten A. Load (`$0000` + Y) to A. Branch to [C2/E5EA](#c2e5ea) if A is zero.

Increment Y. Branch to [C2/E5DB](#c2e5db) if minus.

Jump to Subroutine C2/E5ED to get Dakuten. Push A to stack. And A with `#$00FF`, and store it to (`$7E0000` + X). Pull stack to A. Exchange bytes in A and and it with `#$00FF`. Store it in (`$7DFFC0` + X). Branch to [C2/E5E4](#c2e5e4).

##### C2/E5DB
Lengthen A, and it with `#$00FF`, and store it to (`$7E0000` + X).

##### C2/E5E4
Increment X by 2, Decrement `$7B` once and branch back to [C2/E5B9](#c2e5b9) if A is not zero.

##### C2/E5EA
Pull a byte to Processor Status from stack, and another to Data Bank Register. Return to Subroutine.