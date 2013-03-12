## File Organisation

the files for the project are put inside the folder src/main
* the class java are put inside the folder src/main/java
* the javascript files and html pages are put inside src/main/webapp
* the properties files and other resources usefull for the project are put inside src/main/resources

the files to test the project are put inside the folder src/test

## Indentation

Avoid lines longer than 80 characters.

When an expression will not fit on a single line, break it according to these general principles:
* Break after a comma.
* Break before an operator.
* Prefer higher-level breaks to lower-level breaks.
* Align the new line with the beginning of the expression at the same level on the previous line.

If the above rules lead to confusing code or to code that's squished up against the right margin, just indent 8 spaces instead.

Here are some examples of breaking method calls:

    someMethod(longExpression1, longExpression2, longExpression3,
               longExpression4, longExpression5);

    var = someMethod1(longExpression1,
                      someMethod2(longExpression2,
                                  longExpression3)); 

Following are two examples of breaking an arithmetic expression. The first is preferred, since the break occurs outside the parenthesized expression, which is at a higher level.

    longName1 = longName2 * (longName3 + longName4 - longName5)
                + 4 * longname6; // PREFER

    longName1 = longName2 * (longName3 + longName4
                             - longName5) + 4 * longname6; // AVOID 

Following are two examples of indenting method declarations. The first is the conventional case. The second would shift the second and third lines to the far right if it used conventional indentation, so instead it indents only 8 spaces.

    //CONVENTIONAL INDENTATION
    someMethod(int anArg, Object anotherArg, String yetAnotherArg,
               Object andStillAnother) {
        ...
    }

    //INDENT 8 SPACES TO AVOID VERY DEEP INDENTS
    private static synchronized horkingLongMethodName(int anArg,
            Object anotherArg, String yetAnotherArg,
            Object andStillAnother) {
        ...
    }

Line wrapping for if statements should generally use the 8-space rule, since conventional (4 space) indentation makes seeing the body difficult. For example:

    //DON'T USE THIS INDENTATION
    if ((condition1 && condition2)
        || (condition3 && condition4)
        ||!(condition5 && condition6)) { //BAD WRAPS
        doSomethingAboutIt();            //MAKE THIS LINE EASY TO MISS
    } 

    //USE THIS INDENTATION INSTEAD
    if ((condition1 && condition2)
            || (condition3 && condition4)
            ||!(condition5 && condition6)) {
        doSomethingAboutIt();
    } 

    //OR USE THIS
    if ((condition1 && condition2) || (condition3 && condition4)
            ||!(condition5 && condition6)) {
        doSomethingAboutIt();
    }

## Declarations

One declaration per line is recommended.

Try to initialize local variables where they're declared. The only reason not to initialize a variable where it's declared is if the initial value depends on some computation occurring first.

Put declarations only at the beginning of blocks.

    void myMethod() {
        int int1 = 0;         // beginning of method block

        if (condition) {
            int int2 = 0;     // beginning of "if" block
            ...
        }
    }

The one exception to the rule is indexes of for loops, which in Java can be declared in the for statement:

    for (int i = 0; i < maxLoops; i++) { 
        ... 
    }

Avoid local declarations that hide declarations at higher levels. For example, do not declare the same variable name in an inner block:

    int count;
    ...
    myMethod() {
        if (condition) {
            int count = 0;     // AVOID!
            ...
        }
        ...
    }

When coding Java classes or Javascript file, the following formatting rules should be followed:
* No space between a method name and the parenthesis "(" starting its parameter list.
* Open brace "{" appears at the end of the same line as the declaration statement.
* Closing brace "}" starts a line by itself indented to match its corresponding opening statement, except when it is a null statement the "}" should appear immediately after the "{".

example:

    class Sample extends Object {
        int ivar1;
        int ivar2;

        Sample(int i, int j) {
            ivar1 = i;
            ivar2 = j;
        }

        int emptyMethod() {}

        ...
    }

## Statements

Each line should contain at most one statement.

A return statement with a value should not use parentheses unless they make the return value more obvious in some way. Example:
    
    return;
    return myDisk.size();
    return (size ? size : defaultSize);

The if-else class of statements should have the following format :
    
if (condition) {
        statements;
    }

    if (condition) {
        statements;
    } else {
        statements;
    }

    if (condition) {
        statements;
    } else if (condition) {
        statements;
    } else {
        statements;
    }

**Note:** if statements always use braces, {}. Avoid the following error-prone form:

    if (condition) //AVOID! THIS OMITS THE BRACES {}!
        statement;

the loop statement should have the following format :

    for (initialization; condition; update) {
        statements;
    }

    while (condition) {
        statements;
    }

    do {
        statements;
    } while (condition);

the switch statement should have the following format :

    switch (condition) {
    case ABC:
        statements;
        /* falls through */
    case DEF:
        statements;
        break;
    case XYZ:
        statements;
        break;
    default:
        statements;
        break;
    }

the try-catch statement should have the following format :
   
    try {
        statements;
    } catch (ExceptionClass e) {
        statements;
    } finally {
        statements;
    }


## Naming convention

###Package
The prefix of a unique package name is always written in all-lowercase ASCII letters and should be one of the top-level domain names, currently com, edu, gov, mil, net, org, or one of the English two-letter codes identifying countries as specified in ISO Standard 3166, 1981.

###Class*
Class names should be nouns, in mixed case with the first letter of each internal word capitalized. Try to keep your class names simple and descriptive. Use whole words-avoid acronyms and abbreviations (unless the abbreviation is much more widely used than the long form, such as URL or HTML).

###Interface
Interface names should be capitalized like class names.

###Method
Methods should be verbs, in mixed case with the first letter lowercase, with the first letter of each internal word capitalized

###Variable
Variables are in mixed case with a lowercase first letter. Variable names should be short yet meaningful. The choice of a variable name should be mnemonic- that is, designed to indicate to the casual observer the intent of its use. One-character variable names should be avoided except for temporary "throwaway" variables. Common names for temporary variables are i, j, k, m, and n for integers; c, d, and e for characters.

###Constant
The names of variables declared class constants and of ANSI constants should be all uppercase with words separated by underscores ("_")