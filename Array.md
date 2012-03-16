#array (配列)
どの様な配列に対しても、要素としてあらゆる値を格納出来る
##整数のindexを持つ配列
	list = (1,"str",2,"hoge");
	print(list[0]); // 1
	print(list[1]); // str
	print(list[2]); // 2
	print(list[3]); // hoge
空の変数に対してはいつでもインデックスを作成出来る

	local a;
	a[0] = 1;
	a[1] = 4;
	a[10] = "str";
要素数は自動的に拡張される

数値に対して代入すると要素数が入る

	int i = list; // 上の例では4
	int j = a;    // 同11

###多次元配列
但し、ジャグ配列である

	list = ((1,2),(3,4),(5,6));
	list[0][0] == 1;
	list[0][1] == 2;
	list[1][0] == 3;
	list[1][1] == 4;
	list[2][0] == 5;
	list[2][1] == 6;
これも特に初期化しなくてもいきなり深いところにアクセス出来る

###array型
基本組み込み要素としてarray型が予め作成される

	array a = (1,2,3,4);
	array b;
	b[10] = 1;

カンマ区切りリストで値を代入する場合も、要素へのアクセスと拡張も  
暗黙的に作成された配列と動作に違いは無いが  
三つのメンバ関数が追加される

	a.length();
	a.push(v);
	a.foreach(func);

尚これらは、array型のインスタンスとして作成した配列以外に対しても  
`array.length(list);`の様に使用する事が出来る
##連想配列
連想配列もまた空の変数に対してはいつでも要素を作成する事が可能である

	local a;
	a["a"] = 1;
	a["b"] = "str";
	a["foo"] = "bar";

多次元連想配列も通常配列との混合多次元も可能
###基本組み込み関数foreach
第一引数に連想配列を、第二引数に関数を指定する
keyを順に格納した通常の配列を返す

	local list;
	list["test"] = 1;
	list["foo"] = "bar";
	func(k,v) print(k + ":" + v + "\n");
	k = foreach(list, func);
	print("k[0] = " + k[0] + "\n");
	print("k[1] = " + k[1] + "\n");
result:

	test:1
	foo:bar
	k[0] == test
	k[1] == foo

###table型
	table t;
	t.exist("key");
	t.delete("key");
	k = t.keys();
keysはkeyを順に格納した通常の配列を返すが、  
table型のインスタンスを作成した場合はexist、deleteとkyesを含んでしまう  
取り除くのは簡単だが後で考える

これも

	table.exist(list);
	table.delete(list, key);
	k = table.keys(list);
の様に使用可能

##その他
通常の配列と連想配列は一つの変数に対して同時に作成出来る

	local list;
	list[0] = 10;
	list["text"] = "hoge";

index=0の値もkey="text"の値も有効である  
list[1]とlist["1"]は別物である  
arrayの機能とtableの機能はお互いに干渉しない  
上の例でtable.exist(list, 0)はfalseだし  
array.length(list)は1となる(["text"]の存在は考慮されない)

###おまけ
初期案では内部にそのものarrayとtableを用意したのだが  
実際には何故この様(同時に両方扱える)になっているかというと  

	array a;
	a[1] = 2;
	a.length();
を無理なくやる為  
お陰で空変数を作るだけで自動的に中にvectorとmapを持っているが、許せ