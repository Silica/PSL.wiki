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
スクリプト変数が直接そこにあるかの如くvariableクラスのインスタンスを操作することが可能である

整数を格納することが出来る

`variable v = 1;`

浮動小数点数を格納することが出来る

`variable d = 1.0;`

文字列を格納することが出来る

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

variable function(variable &v)型の関数を格納することが出来る  
variable method(variable &this_v, variable &v)  
Cのポインタを格納することが出来る  
PSLのポインタ(参照)変数を作ることも出来る

`variable list(1,2,3);`  
とするとスクリプト上での1,2,3と同じ  
引数6つまでオーバーロードされている．

###演算
operator=はコピーを作成する  
コピーコンストラクタもコピーしようとするが、戻り値最適化には注意すること．  
(これらをコピーではなく内部の参照の差し替えとするコンパイルオプションが検討されている)

各種演算子はスクリプト内と同じ様に扱える様にオーバーロードされているが、  
&は当然ながら使用していない、代わりに.pointer()を利用する．  
++と--はどちらも定義されていない．  
operator()は6つの引数までオーバーロードされている．  
それ以上直接渡したい場合は各個数の定義を参考に各自で変更を加えること．

部分配列の参照をしたい場合は[variable(2,4)]の様にする

型破壊代入演算子:=は  
.assignment(const variable&)を使う  
.substitution(const variable&)も存在する  
(operator=を参照の差し替えとする場合にはこちらかcloneを利用することになるであろう)

variableから主要な各種基本型への暗黙の変換も定義されている  
ポインタに対してはテンプレートによってあらゆるポインタに暗黙変換可能  
(PSLの)stringにも変換可能だが、コンパイラによっては問題を起こす  
その場合.toString()を利用すること  
const char*が必要な場合はそこから更に.toString().c_str()  
const wchar_t*が必要な場合は.toString().w_str()とする  
variableから直接const char*に対しての暗黙変換、また.c_str()が利用可能だがあまり推奨されない  
(文字列の寿命の関係で内部でローカルstatic変数を使用する)

暗黙変換だけでは問題がある場合もある為  
static_castを使わずとも明示的な変換を行うメソッド  
toInt、toDouble、toBool、toPointer<>も存在する

* type()  
enum variable::Typeの値を返す
* clone()  
明示的コピー作成
* ref()  
v = x.ref()でvはxと同じものを指す  
メンバ変数に保存する際などにご利用下さい
* length()  
配列要素数を返す
* push(const variable &v)  
配列の要素を追加する  
または特殊な型用の特殊な値の設定に使う
* exist(const string &s)  
メンバが存在するかを返す
* keys()  
メンバ名の文字列を持つ配列を返す
* set(const string &s, const variable &v)  
メンバを設定する  
vのコピーを作るのではなく、渡したvそのものがメンバとなる
* del(const string &s)  
メンバを削除する
* instance()  
スクリプトでclass instance;とするのと同じことを  
variable instance = Class.instance();で出来る

###enum variable::Type
* NIL // 何もない型
* INT // 整数
* HEX // 符号無し16進数
* FLOAT // 浮動小数点数
* STRING // 文字列
* POINTER // PSLポインタ(参照)
* RARRAY // 参照配列(カンマ並びのリスト)
* OBJECT // オブジェクト
* METHOD // PSLメソッド
* CFUNCTION // function
* CMETHOD // method
* CPOINTER // Cポインタ
* THREAD // コルーチンスレッド
* BCFUNCTION // バインドしたC関数
* CCMETHOD // バインドしたクラスメソッド

type()メソッドが返してくる他  
variableのコンストラクタに与えることでその型の変数を作成することが可能である  
対応しているのは  
NIL,INT,HEX,FLOAT,STRING,POINTER,RARRAY,THREAD