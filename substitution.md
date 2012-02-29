#代入
##PSLにおける変数への値の代入

    i = 1;
    str = "str";

空の変数に値を代入した時点で型が決定する  
その後  
`i = str;`  
としてもiに"str"は格納されない(0になる)  
この状態でiに"str"を代入したい場合は  
`i := str;`  
とする


PSLでは  
=をsubstitution演算子  
:=をassignment演算子  
と呼称している

##多重代入
`a,b = 1,2;`

`a,b = b,a; // swap`