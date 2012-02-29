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

###Function Call
`FunctionName(ArgumentList);`

`func(i);`

`returnvalue = func(i);`

`v = func(i) + x;`