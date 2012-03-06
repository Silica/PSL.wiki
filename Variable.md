#Variable (変数)
## PSL variable
PSLでの変数の扱いについて．
###宣言は必要無い
自動的に最内スコープのローカル変数として割り当てられる．
###明示的な宣言
グローバル変数

`global x;`

ローカル変数

`local x;`

静的変数

`static x;`

型の指定

`int i;`

同時に

`global int i;`

###扱える型

    int i = 0;
    hex h = 0x0000;
    float f = 0.0;
    string s = "str";
    local l;
    l[0] = 1;
    l[1] = 2;
    local t;
    t["foo"] = "bar";

[[type]]

###型の決定と変更
空の変数に値を代入(=)した時点で型が決定する  
一度決定した型は別の値を代入しても上書きされることはない  
型を上書きして代入したい場合は別の演算子を使う(:=)  
[[substitution]]

...執筆中
## C++ variable class
PSLの動作はvariableクラスの実装によって規定されていると言っても過言ではない．

整数を代入することが出来る

`variable v = 1;`

浮動小数点数を代入することが出来る

`variable d = 1.0;`

文字列を代入することが出来る

`variable str = "string";`

配列として使うことが出来る

    variable array;
    array[0] = 1;
    array[1] = 2;
    int i = array.length(); // 要素数

要素数は自動的に拡張される

連想配列として使うことが出来る

    variable table;
    table["foo"] = "bar";
    variable key = table.keys() // キーの配列を受け取る

一つのvariableで配列と連想配列を同時に扱うことが出来る

    variable table;
    table["foo"] = "bar";
    table[0] = 1;
    table["0"] = 2; // 0とは別物である

...執筆中