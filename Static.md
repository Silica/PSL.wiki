#Static
スクリプト内スタティック変数
##宣言
`static name`  
空変数として作成される

`static type name`  
type型の変数として作成される

static宣言は、他の変数宣言と違い  
既にその名前のstatic変数が存在する場合に変数の作り直し(置き換え)が行われない

	func()
	{
		static i = 0;
		print(i++);
	}

	func();
	func();
	func();

これは012と表示される  
再宣言による変数の置き換えが行われる場合、これが000となってしまうであろう

##アクセス
static変数には次の様な形で関数外からのアクセスが可能

	func()
	{
		static i = 0;
		print(i++);
	}

	func();
	print(func.i);

宣言行が初めて実行された時に作成されるので  
funcを一度も呼び出す前にアクセスしても無効であることに注意

但し、PSLは存在しないメンバにアクセスした場合に自動的に作成されてしまうので  
先にfunc.iにアクセスしてからfunc()を実行した場合  
static変数iは既に存在すると解釈されi = 0;は実行されない  
十分に注意すること

##[関数内関数](function)
	func(int a)
	{
		print(a);

		innnerfunc(b)
		{
			print(b+10);
		}
	}

innerfuncはfuncのstatic変数の扱いである  
但し、定義された関数はコンパイル時に作成される(実行時構築ではない)  
だからこそ、上と同様にfunc.innnerfuncとアクセスすることも可能である