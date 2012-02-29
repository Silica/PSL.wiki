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