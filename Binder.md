#Binder
PSLにはC++の関数やクラスをスクリプトから容易に扱える様にする為のバインダがあります  

##関数を登録する
	PSLVM p;
	p.addFunction("FunctionName", &func);

とすることで任意の関数funcをスクリプト側にFunctionNameの名前で登録することが出来ます．

引数や返り値は[[variable]]で扱える型なら何でもよく、  
引数の数は6つまでです．(それより多い関数を自動的に登録したい場合はbinder.hを拡張して下さい)

複数同時に登録する場合は

	p.addFunction("func1", &func1)
		("func2", &func2)
		("func3", &func3);

と出来ます

##クラスを登録する
	class MyClass
	{
	public:
		MyClass(int i){member = i;}
		int getMember(){return member;}
		void setMember(int i){member = i;}
	private:
		int member;
	};

というクラスがあるとして

	MyClass inst;
	p.addClass<MyClass>("ClassName", &func)
		("getMember", &MyClass::getMember)
		("setMember", &MyClass::setMember)
		.instance("instance", &inst);
	// またはクラスの登録だけを先に行い
	p.addInstance("Classname", "instance", &inst);
	// とすることも出来ます

とするとスクリプト側にグローバル変数instanceが登録されます．  
メソッドの引数の数は同じく6つまでです．

	print(instance.getMember());
	instance.setMember(10);

の様にアクセスする事が可能になります．  
またClassNameもスクリプトグローバル変数として登録されますが、  
スクリプト側から直接これだけを扱うことは出来ません(自動的にnewする様なことはない)  
newする関数も登録すれば扱う方法はありますが、詳しい説明はまた今度  
addInstanceでも見ておいて下さい