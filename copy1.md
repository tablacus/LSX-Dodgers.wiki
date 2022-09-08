# ファイルをコピーする
LSX-Dodgers、MSX-DOSで動作します。

FCB1とFCB2を両方使う場合はFCB1の領域(37バイト)にFCB2が重なっているのでFCB2を移動させてから使います。

```COPY1.ASM
;	COPY

SYSTEM	EQU	0005H		;システムコール
FCB1	EQU	005CH		;1番目の引数のFCB
FCB2	EQU	006CH		;2番目の引数のFCB
DTA1	EQU	0080H

BUFAD	EQU	1000H
BUFSZ	EQU	0400H

	ORG	0100H

	JP	START		;0C3HはZ80ではJPだが、i8086ではRETなので
START:				;間違えてMS-DOS環境で実行しても即終了できる
	LD	HL,FCB2		;引数が2つの場合はFCB1とFCB2が重なっているので
	LD	DE,FCB_DEST	;FCB2を移動させて使う
	LD	BC,12		;ドライブ(1)＋ファイル名(8)＋拡張子(3)=12
	LDIR

	LD	DE,FCB1		;転送元FCB
	LD	C,00FH		;ファイルのオープン(_FOPEN) CP/M MSX-DOS
	CALL	SYSTEM
	OR	A
	JP	NZ,0		;失敗したら終了

	LD	DE,FCB_DEST	;転送先FCB
	LD	C,016H		;ファイルの作成(_FMAKE) CP/M MSX-DOS
	CALL	SYSTEM
	OR	A
	JP	NZ,EXIT3	;失敗したら終了

	LD	HL,1
	LD	(FCB1+14),HL		;レコードサイズを1にする
	LD	(FCB_DEST+14),HL	;レコードサイズを1にする

	LD	HL,0		;FCB1を使う場合はランダムレコードを初期化する
	LD	(FCB1+33),HL	;ランダムレコードを0にする
	LD	(FCB1+35),HL

	LD	DE,BUFAD	;データの読み書き先
	LD	C,01AH		;DTAの設定(_SETDTA) CP/M MSX-DOS
	CALL	SYSTEM
LOOP1:
	LD	DE,FCB1
	LD	HL,BUFSZ	;データを読み出すサイズ（バイト単位）
	LD	C,027H		;ランダムブロック読み出し(_RDBLK) MSX-DOS
	CALL	SYSTEM
	CP	0FFH
	JR	Z,EXIT2		;失敗したら終了
	PUSH	AF
				;HLには読み込んだデータ数が入っている
	LD	DE,FCB_DEST
	LD	C,026H		;ランダムブロック書き込み(_WRBLK) MSX-DOS
	CALL	SYSTEM
	CP	0FFH
	JR	Z,EXIT4		;失敗したら終了

	POP	AF
	OR	A		;A=0の場合はバッファサイズすべて読み込みできたなので、まだ読み込みできていない残りがある
	JR	Z,LOOP1		;A=1の場合はすべて読み込み完了している
EXIT2:
	LD	DE,FCB_DEST
	LD	C,010H		;ファイルのクローズ(_FCLOSE) CP/M MSX-DOS
	CALL	SYSTEM
EXIT3:
	LD	DE,FCB1
	LD	C,010H		;ファイルのクローズ(_FCLOSE) CP/M MSX-DOS
	CALL	SYSTEM

	JP	0		;プログラム終了
EXIT4:
	POP	AF
	JR	EXIT2

FCB_DEST:			;FCBは37バイト
	DB	0,0,0,0, 0,0,0,0, 0,0,0,0
	DB	0,0,0,0, 0,0,0,0, 0,0,0,0
	DB	0,0,0,0, 0,0,0,0, 0,0,0,0, 0
```
使い方
```
A>COPY1 FOO.TXT B:BAR.TXT
```
FOO.TXTをB:BAT.TXTにコピーします。