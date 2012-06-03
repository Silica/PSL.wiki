#Closure
	int x = 1;
	c = $(){print(x);};
	c(); // 1

##$演算子 CLOSURE命令
$は単体の演算子である  
ローカル変数への参照を無名関数に渡したに過ぎない

`$a`とすればローカル変数aに対し、ローカル変数への参照をメンバとして登録する

	int x = 1;
	$a;
	print(a.x); // 1

尚、参照ではなくコピーを渡すことも出来る  
コンパイルオプションで切り替える

##注意点
クロージャ命令は命令を実行した時のローカル変数を、対象のメンバとして登録する  
対象のメンバというのはつまり、内側から見ればstatic変数のことなので  
クロージャを重ねた場合には伝播しない

	list = (1,2,3);
	int total = 0;
	foreach(list, $(x){
		total += x;
	});
	print(total);

これはいい

	list = (1,2,3),(4,5,6),(7,8,9);
	int total = 0;
	foreach(list, $(x){
		// ここからはstatic変数としてtotalを参照する事が出来るが
		foreach(x, $(y){
			// static変数は渡されない為にここからは見えなくなっている
			total += y; // よってこのtotalは外から渡されてきたtotalではなく
			// この中で新たに作られたローカル変数である
		});
	});
	print(total);

回避するには一旦ローカル変数に渡す必要がある

	list = (1,2,3),(4,5,6),(7,8,9);
	int total = 0;
	foreach(list, $(x){
		ref t = total;
		foreach(x, $(y){
			t += y;
		});
	});
	print(total);

変える(static変数も渡す様にする)かもしれない