### Storing the answer when the calculator finishes parsing can be done somewhat easily.

The main idea is that you use a global variable that has the same type as your nonterminal symbol.

By default, the bison parser will use int as your default type for [nonterminal](https://en.wikipedia.org/wiki/Terminal_and_nonterminal_symbols) symbols.

But I use double in my code so we'll go with double.

First, create a global variable in the first part of the parser code
```
// calc.y
%{ // First part
//.... stuff stuff stuff



    double res;
// .... stuff stuff stuff
%}
```

Then in your main nonterminal symbol that handles all the input, assign the result to <em>res</em>
``` 
// calc.y
// Second part 
%%
// .... stuff stuff stuff
pline : expr { .... res=$1; .... }


// .... stuff stuff stuff

%%
```


Finally, create your own function that returns the result in bison

``` 
// calc.y
// Third part
double function_that_returns_result(.....) {


    return res;
}
```


You can then compile the whole code base as a library to use the new function. Just see the usage and the compile section in README.md