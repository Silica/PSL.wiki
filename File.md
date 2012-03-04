	ref f = *file.open("sample.txt");
	str = f.read(100);

or

	file f;
	f.open("sample.txt");
	str = f.read(100);

or

	file f.open("sample.txt");
	str = f.read(100);
