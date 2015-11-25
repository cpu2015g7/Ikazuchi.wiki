# アーキテクチャ
Ikazuchi MIPS subset

# データフォーマット
- ワード(32bit)
- 単精度浮動小数点数(32bit)

# レジスタ
- レジスタは32個
- 浮動小数点数レジスタと共用
 - $zero (定数の 0)
 - $at
 - $v0-$v1
 - $ao-$a3
 - $t0-$t7
 - $s0-$s7
 - $t8-$t9
 - $k0-$k1
 - $gp
 - $sp (スタックポインタ)
 - $fp
 - $ra (戻りアドレス)

# アドレッシングモード
 - ディスプレースメント付きレジスタ間接
  - lw $rt, offset($rs)

# 命令セット
#### コア命令
| 命令             | 動作        | 形式 | コード                                    |
|:-----------------|:--------------|:---|:-----------------------------------------|
| add $d, $s, $t   | $d = $s + $t  | R | `0000 00ss ssst tttt dddd d000 0010 0000` |
| addi $t, $s, imm | $t = $s + imm | I | `0011 00ss ssst tttt iiii iiii iiii iiii` |
| sub $d, $s, $t   | $d = $s - $t  | R | `0000 00ss ssst tttt dddd d000 0010 0010` |
| ori $t, $s, imm | $t = $s or imm | I | `0011 01ss ssst tttt iiii iiii iiii iiii` |
| sw $t, offset($s) | M[$s + offset] = $t | I | `1010 11ss ssst tttt iiii iiii iiii iiii` |
| lw $t, offset($s) | $t = M[$s + offset] | I | `1000 11ss ssst tttt iiii iiii iiii iiii` |
| slt $d, $s, $t   | $d = $s < $t ? 1 : 0 | R | `0000 00ss ssst tttt dddd d000 0010 1010` |
| beq $t, $s, imm | if($t == s) PC += (imm<<2) + 4; else PC += 4 | I | `0001 00ss ssst tttt iiii iiii iiii iiii` |
| bne $t, $s, imm | if($t != s) PC += (imm<<2) + 4; else PC += 4 | I | `0001 01ss ssst tttt iiii iiii iiii iiii` |
| fslt $d, $s, $t  | $d = $s < $t ? 1 : 0 | R | `0000 00ss ssst tttt dddd d000 0010 1011` |
| fneg $d, $s      | $d = -$s             | R | `0000 00ss sss0 0000 dddd d000 0010 1100` |
| f2i  $d, $s     | $d = f2i($s)  | R | `0000 00ss sss0 0000 dddd d000 0010 1101` |
| i2f  $d, $s     | $d = i2f($s)  | R | `0000 00ss sss0 0000 dddd d000 0010 1110` |
| flr  $d, $s     | $d = floor($s)| R | `0000 00ss sss0 0000 dddd d000 0010 1111` |

#### コア命令2
| 命令             | 動作        | 形式 | コード                                    |
|:-----------------|:--------------|:---|:-----------------------------------------|
| sll $d, $t, h   | $d = $t << h  | R | `0000 00-- ---t tttt dddd dhhh hh00 0000` |
| srl $d, $t, h   | $d = $t >> h  | R | `0000 00-- ---t tttt dddd dhhh hh00 0010` |
| j target        | PC = target   | J | `0000 10ii iiii iiii iiii iiii iiii iiii` |
| jr $s           | PC = $s       | R | `0000 00ss sss0 0000 0000 0000 0000 1000` |
| jal target      | R31 = PC; PC = target | J | `0000 11ii iiii iiii iiii iiii iiii iiii` |

#### 特殊命令
| 命令             | 動作        | 形式 | コード                                    |
|:-----------------|:--------------|:---|:-----------------------------------------|
| rsb $s           | $s の下位8bitを出力 | I | `1111 11ss sss0 0000 0000 0000 0000 0000` |
| rrb $t           | $t の下位8bitに入力 | I | `1111 10-- ---t tttt ---- ---- ---- ----` |
| hlt              | 停止する           | I | `1111 0000 0000 0000 0000 0000 0000 0000` |

#### 浮動小数点数命令
| 命令             | 動作        | 形式 | コード                                    |
|:-----------------|:--------------|:---|:-----------------------------------------|
| fadd $d, $s, $t | $d = $s + $t  | R | `0010 11ss ssst tttt dddd d000 0010 0000` |
| fmul $d, $s, $t | $d = $s * $t  | R | `0010 11ss ssst tttt dddd d000 0000 0010` |
| finv $d, $s     | $d = 1. / $s  | R | `0010 11ss sss0 0000 dddd d000 0000 0011` |
| fsqrt  $d, $s   | $d = sqrt($s)| R | `0010 11ss sss0 0000 dddd d000 0001 1000` |
| f2i  $d, $s     | $d = f2i($s)  | R | `0010 11ss sss0 0000 dddd d000 0010 1101` |
| i2f  $d, $s     | $d = i2f($s)  | R | `0010 11ss sss0 0000 dddd d000 0010 1110` |
| flr  $d, $s     | $d = floor($s)| R | `0010 11ss sss0 0000 dddd d000 0010 1111` |


# リンク
http://is2015.hermite.jp/w/index.php/CPU%E5%AE%9F%E9%A8%937%E7%8F%AD