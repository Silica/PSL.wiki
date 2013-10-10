#Coroutine
	func()
	{
		int i = 0;
		yield "aaa" + i++;
		yield "bbb" + i++;
		yield "ccc" + i++;
		return "ddd" + i++;
	}
	thread t = func;
	while (t)
		print(t());
result:  
`aaa0bbb1ccc2ddd3`

##値の受け渡し
初回呼び出し時には通常通りに引数を受け取る、更に  
`x = yield;`  
yield演算子はスレッド再開時に受け取った引数を返す  
これを利用することでクロージャの様な物を実現出来る(この項はクロージャ導入前に書かれました)

	func(x)
	{
		while (1)
		{
			y = yield;
			print(x + y);
		}
	}

	(thread t = func)(1); // x = 1
	t(2);
	t(4);
	t(6);
result:  
`357`

終了時にスタック残存警告出るけど気にすんな！

##その他の仕様
	func(x) while(x) yield--x;

	thread t = func;
	t2 = thread(func); // お好きな書き方でどうぞ
	thread t3 = (x){while(x)yield--x;}; // 無名関数も可

	while (t) // 実行可能であればtrue
		print(t(5)); // 普通の関数呼び出し形式
	print(t()); // 死んだスレッドを呼び出しても特に問題はない

	t2(5);
	print(t2.x); // ローカル変数にアクセス出来る！

	t4 = t2;
	print(t2());
	print(t4()); // 状態ごとコピー出来る！

##C++側からの扱い
	PSLBM vm;
	variable func = vm.get("func");	// yieldを含む関数
	variable t = vm.get("t");	// thread化したオブジェクト

	// C++内でthread化することも出来る
	variable thread = vm.get("thread");	// thread型
	variable t2 = thread.instance();	// thread型のオブジェクトを作る
	t2 = func;	// スクリプトで thread t2 = func; とするのと同じ

	// 使い方はスクリプト内と同じ
	while (t)	// threadが生きていればtrue
		t(10);	// yieldからyieldまで実行