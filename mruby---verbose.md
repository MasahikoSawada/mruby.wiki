# mruby --verboseの結果を理解する
コマンドは、`mruby --verbose test.rb`で、test.rbの中身は、

```ruby
a = 1
a = a + 1
put a
```

で、`mruby --verbose`の結果。

```
00001 NODE_SCOPE:
00001   local variables:
00001     a
00001   NODE_BEGIN:
00001     NODE_ASGN:　　　　　　　★a = 1の部分。ASSIGNのNODEで、leftにa、rightに10。
00001       lhs:
00001         NODE_LVAR a
00001       rhs:
00001         NODE_INT 1 base 10
00002     NODE_ASGN:　　　　　　　★a = a + 1の部分。ASSIGNのNODEで、leftにa、rightに'+'の関数(NODE_CALL)とその引数に1。
00002       lhs:
00002         NODE_LVAR a
00002       rhs:
00002         NODE_CALL(.):
00002           NODE_LVAR a
00002           method='+' (106)
00002           args:
00002             NODE_INT 1 base 10
00003     NODE_FCALL:　　　　　　★ puts aの部分。putsは、NODE_FCALLで呼ばれる。
00003       NODE_SELF
00003       method='puts' (390)
00003       args:
00003         NODE_LVAR a
以下、よくわからん
irep 0x220b870 nregs=5 nlocals=2 pools=0 syms=2 reps=0
file: ../work/hash.rb
    1 000 OP_LOADI	R1	1		; R1:a    ★R1に1を入れる
    2 001 OP_MOVE	R2	R1		; R1:a　　　★R2に1を代入
    2 002 OP_ADDI	R2	:+	1　　　　　　　　　　　　　★R2に1を加算?
    2 003 OP_MOVE	R1	R2		; R1:a　　　★R2の値をR1代入
    3 004 OP_LOADSELF	R2		　　　　　　　　　　　　　　★現在のselfをR2に代入・・・？
    3 005 OP_MOVE	R3	R1		; R1:a　　　★R1をR3に代入
    3 006 OP_SEND	R2	:puts	1　　　　　　　　　　　　　★R2の内容をputsに送る？
    3 007 OP_STOP

2
```

## 解説