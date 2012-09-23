#Embeddable Script(組み込みスクリプト)
PSL can call C++ function  
C++ can call PSL function

ライブラリのリンクなどは必要ありません  
あなたのソースファイルからPSL.hをincludeする  
それだけで使えます

##C++ class
名前空間PSLに入っています
###[[string]]
PSL文字列を扱う為の型

	string s;
	s.c_str();	// const char*
	s.w_str();	// const wchar_t*
	// 上はstring::wstringからの暗黙の変換を期待している、明示的には
	s.w_str().c_str();

###[[variable]]
PSL変数を扱う為の型  
数値や文字列の他に  
variable function(variable &v)  
variable method(variable &this_v, variable &v)  
の二つの型の関数を扱える

###[[PSLVM]]
PSLバーチャルマシン
* loadString(const string &str)			// 文字列をソースとしてコンパイルする
* loadScript(const string &filename)	// ソースを読み込んでコンパイル、またはバイトコードを読み込む
* loadCompiledCode(std::FILE *fp, unsigned long size)	// コンパイル済みバイトコードを読み込む
* loadCompiledCode(const string &filename)
* writeCompiledCode(std::FILE *fp)		// コンパイル済みのバイトコードを出力する
* writeCompiledCode(const string &filename)

ここまでは全てenum PSLVM::error列挙体の値を返す

	NONE = 0,
	FOPEN_ERROR,
	PARSE_ERROR,
	NOT_COMPILED_CODE,

* get(const string &name)	// スクリプトグローバル変数を取得する
* add(const string &name, const variable &v)	// スクリプトグローバル変数を設定する
* run(const variable &arg = 0)	// スクリプト実行する

getの戻り値は特殊な内部の型で、一度variableで受けなければ数値や文字列に変換は出来ない  
getはグローバル変数の持つ値を取得するのではなく  
スクリプトグローバル変数そのものを取得する  
変数の値はされ、受け取った変数を操作すればスクリプトグローバル変数も書き換わる

addは変数の値ではなく、[[variable]]そのものを登録する  
つまりこちらも登録された変数は内外で共有される  
一時的な[[variable]]以外のもの(メンバ変数として所持しているものや、グローバルなvariable等)を登録する場合は注意すること

runの際に引数を渡せる、スクリプトは一番外側のローカル変数argとして受け取る  
一番外側でリターンした値を返す  
それもvariableでしか受けられない

また関数やクラスを登録する為のバインダがある

##[[binder]]

###C関数の登録

	p.addFunction("func", func);
	p.addFunction("func2", func2);
または連続登録時の省略形もある

	p.addFunction("func", func)("func2", func2);

###C++クラスの登録

	MyClass myinstance;
	p.addClass<MyClass>("classname")
		("method", &MyClass::method)
		("method2", &MyClass::method2)
		.instance("instancename", &myinstance);
または

	p.addInstance("classname", "instancename", &myinstance)
classname、instancename、どちらもスクリプト側のグローバル変数として登録される  
それ向けに調整したメソッドが無いとclassnameをスクリプトで直接扱うことは出来ない  
(classname instance;とか出来ない(出来るけどしても意味無い、MyClassのインスタンスまで自動的に作られたりはしない))

##sample
	using namespace PSL;
	PSLVM p;
	if (p.loadScript(argv[1]))
		return 0;
	variable v = p.run();			// スクリプトのグローバル領域でreturnした値が返ってくる
	variable func = p.get("func");	// グローバル変数の取得(関数も変数に入る)
	variable r = func(1);			// そのまま呼び出せる

##ビルド関連
PSLのビルド(つまりincludeしたソースのコンパイル)にはRTTIも例外処理も必要ありません

PSL.hにはPSLの幾つかの動作を変更する為の[コンパイルオプション](compile-option)が存在します
defineの有無で切り替えます

PSLは標準の[コンパイルオプション](compile-option)では能動的には例外を投げません  
但し、bad_allocは全く考慮していません