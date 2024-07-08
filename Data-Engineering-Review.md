# Python

## Functions

2 types of parameters that we can specify when passing inputs into functions?
- Positional
  ```
  def add2nums(a,b):
     # do something here
  ```
- Named parameters
  - Allow us to use the variable name of the input parameters to assign values to them.
  - add2nums(a=23,b=42)

Positional parameters allow for optional parameters, how do we do this?
How can I create a function that has an unknown quantity of positional parameters?
```
def add2nums(*args)
```
args is just the variable name, it can be what ever you want it to be.

But what data type will args be inside the body of your function?
- List (Python name for an array)

What is **kwargs?
It does not have to be called kwargs, again it can be what ever you want to call the variable in your function definition.
Key word arguments.  Which means what data type will I be working with in my Python function?
- Dictionary (key/value pairs)

Default input parameter values.  Adding =value to the parameter name.
e.g.
```
def add2nums(a,b=42):
```
If you have a default the input parameter can be skipped to use the default, e.g.  x=add2nums(13),  or  x=add2nums(a=13)

## Libraries - Modules.

Module contain - Functions, variables (constants), classes.

A collection (or directory) of modules is called a **PACKAGE**.

How do I include a module into my Python script?
- import
What ways can we import modules;
- import _moduleName_
  - Functions and variables have to be explicitly named using the moduleName.
- import _moduleName_ as _alias_
  - example: import **datetime** as **dt**
- from _moduleName_ import _functions_
  - Of we could specify * after the **import** key word to include all functions
  - What namespace does the above import the functions/variables into **main**
  - What issues might occur if we import in this manner?
    - Naming conflict. I might already have a function called bob() in my script and _moduleName_ might also have a bob() function.


# Data Engineering