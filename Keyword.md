#PSL Keyword
##予約語
本質的な意味で予約された識別子は存在しません  
あらゆる名前の変数を作成可能ですが  
構文解析上意味のある語が出てきた場合はそちらの解釈が優先されます

    global return = 1; // ok
    return = 1; // parse error

##意味のある語
[[global]]  
[[local]]  
[[static]]  

[[if]]  
else  
[[for]]  
[[while]]  

[[return]]  
[[break]]  
[[continue]]  
[[yield]]  
[[goto]]  
