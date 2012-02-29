#reference
##PSL
###reference
	int a = 1;
	ref r = a;
	r += 2;
	if (a == 3)	// true
		print("true!");
###pointer
	int a = 1;
	r = &a;
	*r += 2;
	if (a == 3)	// true
		print("true!");
or

	int a = 1;
	pointer p = a;
	*p += 2;
	if (a == 3)	// true
		print("true!");

##C++ variable
###reference
	variable v = 1;
	variable r = v.ref();
	v += 2;
	if (r == 3)	// true
		printf("true!");

`variable &r = v; // C++ reference`
###pointer
	variable v = 1;
	variable p = v.pointer();
	*p += 2;
	if (v == 3)	// true
		printf("true!");

`variable *p = &v; // C++ pointer`
