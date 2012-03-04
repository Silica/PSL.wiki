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