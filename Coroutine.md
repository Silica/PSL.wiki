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
これを利用することでクロージャの様な物を実現出来る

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