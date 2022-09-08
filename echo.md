# コマンドラインのパラメータをそのまま表示する
LSX-Dodgers、MSX-DOS、CP/Mで動作します。

コマンドラインのパラメータはデフォルトのDTA(0080H)に入力した文字数

DTA+1(0081H)に入力された文字列が格納されます。

```ASM
;	ECHO

SYSTEM	EQU	0005H		;システムコール
FCB1	EQU	005CH		;1番目の引数のFCB
FCB2	EQU	006CH		;2番目の引数のFCB
DTA1	EQU	0080H

	ORG	0100H

	JP	START		;0C3HはZ80ではJPだが、i8086ではRETなので
START:				;間違えてMS-DOS環境で実行しても即終了できる
	LD	A,(DTA1)	;入力した文字数
	OR	A
	JP	Z,0		;文字数が0ならプログラム終了

	LD	B,A
	LD	HL,DTA1+1	;DTA1+1から入力した文字列が格納されている
LOOP1:
	LD	E,(HL)
	INC	HL

	PUSH	BC		;CP/MやMSX-DOSではシステムコールでレジスタが破壊される
	PUSH	HL
	LD	C,2		;コンソール出力(_CONOUT) CP/M MSX-DOS
	CALL	SYSTEM
	POP	HL
	POP	BC
	DJNZ	LOOP1

	JP	0		;プログラム終了
```
使い方
```
A>ECHO foo bar
```