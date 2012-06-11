#Operator
##Unary Operator
###+
###-
###*
dereference  
(cf.[[reference]])
###&
[[reference]]
###!
###~
###++
    i = 1;
    j = i++; // j == 1
    k = ++i; // k == 3
###--
###$
[[Closure]]
##Binary Operator
二項演算の結果とその型は左項に従う
###+
addition
###-
subtract
###*
mul
###/
div
###%
mod
###&
bit and
###|
bit or
###^
bit xor
###<<
left shift
###>>
right shift
##Ternary Operator
###?:
condition ? true-expression : false-expression
##[[comparison]] operator
###==
###!=
###<=
###>=
###<
###>
##logical operator
###&&
###||
##[[substitution]] operator
###=
###+=
###-=
###*=
###/=
###%=
###&=
###|=
###^=
###<<=
###>>=
##[[assignment]] operator
###:=
##[[function]] call
###()
###`
##array index
###[]
##member access
###.
##list
###,
###()
##優先順位
* 単項サフィックス 後置++ 後置-- [] 関数呼び出し() メンバアクセス.
* 単項プレフィクス 単項+ 単項- ! ~ 前置++ 前置-- アドレス& デリファレンス* クロージャ$
* * / %
* + -
* << >>
* &
* ^
* |
* < <= > >=
* == !=
* &&
* ||
* ?: (演算子とは違うがlocal global staticや変数の宣言はここ)
* ,
* = := その他代入演算子 yield

Cとの違いは  
ビット演算子の優先順位が比較演算子よりも高い(それが自然だと思うよ？)  
多重代入の為にカンマ演算子の優先順位が代入演算子よりも高い

宣言を普通の式の中で扱う、仮引数も式である、の理由により  
int a,b,c;は書けるがCとは意味が異なる．  
意図通りに行う場合は仮引数に書くのと同様にint a, int b, int c;とする必要がある．  
その余波でx ? int a : string a;みたいな変態宣言も書ける．

a = yield b = c;は  
bにcを代入してbをyield、再開時に受け取った値をaに代入、です．  
違ったら実装ミスです．