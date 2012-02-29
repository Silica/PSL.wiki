#Embeddable Script
##PSL can call C++ function
variable(variable&)

...
##C++ can call PSL function

    PSL p;
    p.LocdScript("sample.psl");
    variable func = p.get("funcname");
    variable arg = 1;
    func(arg);

`variable(variable&)`

...