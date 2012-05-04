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
