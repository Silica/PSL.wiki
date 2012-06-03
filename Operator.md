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
##assignment operator
###:=
##function call
###()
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
* ?: (演算子とは違うがlocal global staticの宣言はここ)
* ,
* = := その他代入演算子 yield