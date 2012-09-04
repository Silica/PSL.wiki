#string (文字列)
##PSLの文字列型
###リテラル
"aaa"  
ダブルクォーテーションで囲まれた文字列リテラルは  
\n \t \"が変換される  
ただの\は特に何もしない  
なので\nという文字列そのものは書けない

'aaa'  
シングルクォーテーションで囲まれた文字列リテラルは  
何の変換もしない  
'を書くことは出来ないが"は書ける

###+
文字列を連結する  
`"abc" + "def" == "abcdef"`
###-
後ろn文字を削る  
`"abcdef" - 2 == "abcd"`
###/
先頭n文字  
`"abcdef" / 2 == "ab"`
###%
先頭n文字を削る  
`"abcdef" % 2 == "cdef"`
###*
n個繰り返した文字列  
`"abc" * 2 == "abcabc"`

###単項-
文字列を反転する  
`-"abc" == "cba"`

###strlib.length
文字列の長さを取得する  
`strlib.length("abcdef") == 6`

###strlib.substr
`strlib.substr("abcdef", 2, 3) == "cde"`  
2文字目から3文字分

###strlib.find
`strlib.find("abcdef", "c", 0) == 2`  
0文字目から探して"c"の文字がある位置を返す  
見付からない場合-1を返す  
尚、単文字しか調べられない

###strlib.rfind
`strlib.find("abcdef", "c", 5) == 2`  
5文字目から逆方向に探す  
末尾から探したい場合は-1を指定するか第三引数を省略すればいい

##string C++ class
数値との相互変換が可能

演算はPSL文字列と大体同じ  
(反転は単項-ではなくreverse()など違いもあるが)  
length,substr,find,rfindもメソッドとして持っている  

内部的にはchar*で保持している(よって全ての演算に於いて文字数とはバイト単位である)  
wchar_t*を渡して初期化することも可能  
PSLVMのインスタンス作成時にsetlocaleしているので問題がある場合は対応すること

c_str()でCタイプ文字列(const char*)を返す

w_str()でconst wchar_t*を返す  
正確に言えば、w_str()が返すのは(PSLの)wstringであり、  
そこからの暗黙の変換を期待している

c_str()で得たconst char*の寿命は元のstringと同じである  
同様にw_str().c_str()で得られるconst wchar_t*の寿命もw_str()が返しているwstringと同じである  
w_str()の返すwstring一時変数からの暗黙の変換で得たconst wchar_t*の寿命が問題である場合は  
一旦wstringで受け取ることで使い回すことも可能である

	const wchar_t *ws = str.w_str();
	foo(ws); // error!

	wstring ws = str.w_str();
	foo(ws.c_str()); // ok
	bar(ws.c_str()); // ok!