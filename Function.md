#Function
##PSL Function
###Function Definition

`FunctionName(ArgumentList)Statement`

    func(i)
    {
        i += 1;
        return i;
    }

    func(i) return i + 1;

inner function

    func(i)
    {
        innerfunc(x)
        {
            return x + 1;
        }
        return innerfunc(i);
    }

内部関数には`func.innerfunc`の形式でアクセスすることも出来る  
尚、内部関数は別に自分を定義した関数のローカル変数にアクセス出来たりはしない

通常形式の関数定義は、コンパイル時に作成される、即ち

    func := 1;
    func(i)
    {
        print(i);
    }
    func(5);
この様な場合、funcの定義は代入式より下に記述してあるが、  
関数funcはコンパイル時に既に作成されており、  
実行時にはfuncにはただ1が代入されるのみである  
結果、`func(5)`の呼び出しは失敗する  

###Function Call
FunctionName(ArgumentList);

`func(i);`

`returnvalue = func(i);`

`v = func(i) + x;`

FunctionName ` ArgumentList;

``func ` i;``

``func3 ` func2 ` func1 ` x,y,z;``  
same as  
`func3(func2(func1(x,y,z)));`  

###Function in Variable

    func(x) return x + 1;
    f = func;
    r = f(1); // r is 2

###Anonymous Function
	(arg){statements;}

無名関数自体は単なる関数リテラルでしかなく、  
それ以上の特別な振る舞いはしない  
[[closure]]

###関数合成
	func(x) return x+1;
	func2(y) print(y+1);
	func3 = func + func2;
	func3(1);

result:
`3`
