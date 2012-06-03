#reference
##PSL
	int a = 1;
	ref r = a;
	r += 2;
	if (a == 3)	// true
		print("true!");
or

	int a = 1;
	p = &a;
	p += 2;
	if (a == 3)	// true
		print("true!");
sample:

	int a = 1;
	int b = 10;
	p = &a;
	p = b;
	print(a);	// 10
	p = &b;
	p = 20;
	print(b);	// 20
	if (p == b)	// true
		print(a + p);	// 30
	a = 20;
	if (p == a)	// false
		hoge;
	if (a == p)	// true
		print(p + a);	// 40

参照型は演算時には概ね指す対象の型と値として振る舞うが  
基本的にはそれ自体は参照型であるので  
`if (p)`はpが指す対象を持っているかどうかだし(!= nullptr)  
pを左項に持ってきた==と!=は指す対象の判定である  
不確実な場合は必ずデリファレンスしてから使う様にすると良い

以前は、C++の参照と同様に完全に対象そのものとして振る舞う参照型と  
変数を指し示すだけのポインタ型が別々に存在していたのだが  
両方存在する意味は無いのではないか？という意見により廃止された

##C++ variable
###reference
	variable v = 1;
	variable r = v.ref();
	v += 2;
	if (r == 3)	// true
		printf("true!");

`variable &r = v; // C++ reference`
###pointer(same as PSL ref)
	variable v = 1;
	variable p = v.pointer();
	p += 2;
	if (v == 3)	// true
		printf("true!");

`variable *p = &v; // C++ pointer`
