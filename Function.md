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

関数には通常の定義構文と  
ぶら下がり文的な定義も可能  
ぶら下がり文的関数定義は内容が識別子から始まる必要があるが  
必ずしもreturnからではなくてもよい  
PSLの関数は最後の式文の結果を自動的に返すので  
`func(i) i + 1;`でも同じである

引数リストは通常の変数宣言同様に型を指定する事も可能  
`func(int i) return i + 1;`の様にする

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
また、この例から分かる通り、定義された関数であってもただのグローバル変数と同じ扱いである

複数の内部関数同士の名前解決に関する注意

    func(i)
    {
        innerfunc(x) return innerfunc2(x+1);
        innerfunc2(x) return x+1;

        return innerfunc(i);
    }

funcがinnerfuncを呼び出し、その中でinnerfunc2を呼び出すことを期待しているが  
それはうまくいかない  
内部関数は自分の親の持つメンバを知ることは出来ない  
期待通りに動かしたければ次の様にグローバルからのフルネームで指定するか、別のやり方を考えること

    func(i)
    {
        innerfunc(x) return func.innerfunc2(x+1);
        innerfunc2(x) return x+1;

        return innerfunc(i);
    }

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

`(バッククォート)は関数適用演算子であり  
左項を関数、右項を引数として関数呼び出しを行う二項演算子である

###Function in Variable

関数は変数に代入することが可能である  
関数を代入した変数を元の関数と全く同様に扱うことが出来る

    func(x) return x + 1;
    f = func;
    r = f(1); // r is 2

戻り値にしたり引数にしたりも普通に出来る

細かいことを言えば、この場合fはfuncと同じものではなくコピーであり  
例えば関数内の[[static]]変数はそれぞれ別の実体を持つ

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