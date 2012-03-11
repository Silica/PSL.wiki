#Class
##Definition
    classname
    {
        int i = 1;
        int j = 2;
        func()
        {
            return i + j;
        }
    }

##Instance
    classname instance;

    instance.i == 1;
    instance.j == 2;
    instance.func() == 3;

##Destructor
if method named "destructor" exist  
that execute automatically when instance deleted

	class
	{
		int i = 2;
		func(x)
		{
			i += x;
		}
		destructor()
		{
			print("i is " + i);
		}
	}
	class c;
	c.func(4);

result:
`i is 6`
##クラスの動的生成
	global class;
	class.i = 2;
	class.func = (x){i += x;};
	class.destructor = (){print("i is " + i);};
	class c;
	c.func(4);

これで上の例と全く同じ効果を持つ

##継承
そんないいものは無い  
動的生成を駆使して頑張れ

クラス自体のコピーも出来るので

	derived = base;
	derived.additionalmember = "default value";
	derived.additionalmethod = (x){print(additionalmember + x);};
	derived.func = (x){print("over ride");};
	derived instance;
ぐらいで