
GDBの使い方をコマンド毎や用途毎（逆引き）にまとめる．
## 基本的な使い方
### ブレークポイントを指定する
```
(gdb) b 行番号
(gdb) b 関数名
(gdb) b ファイル名:行番号
```
### ジャンプ系
```
(gdb) n #関数内入らない
(gdb) s #関数内入る
(gdb) c #処理続行
```
nはnextで関数内はスルー．sはstepで関数内も追跡．cはcontinueで処理続行
ファイル名は（hogehoge.c）みたいな感じでそのまま指定できる（自動補完使える）
### ソースコード表示
```
(gdb) l
```
### 変数の表示
```
(gdb) p 変数名/ポインタ変数名    #変数表示，変数のアドレス
(gdb) p *ポインタ変数名    #ポインタがさす変数の中身
(gdb) p &変数名/ポインタ変数名    #変数のアドレス，ポインタ変数のアドレス
```
また，`(gdb) p/x hoge`みたいな感じで，表示する書式をかえれる． 



|            |        Grouping           |
| Left align | Right align | Center align |
|:-----------|------------:|:------------:|
| This       |        This |     This     |
| column     |      column |    column    |
| will       |        will |     will     |
| be         |          be |      be      |
| left       |       right |    center    |
| aligned    |     aligned |   aligned    |

### 変数の型
```
(gdb) ptype 変数名
```
## コマンド一覧
## 逆引き
