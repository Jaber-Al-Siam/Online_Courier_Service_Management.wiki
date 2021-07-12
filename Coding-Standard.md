# Coding Standards: (Python)

## Naming Conventions:

### Variable Name:

Variable name should in lower case. For multiple word variable the should in **“lower_case_with_underscores”**.
<br/>
<br/>
Example: 
* football_team<br/>
* customer_address<br/>

For Boolean type variable, start with “is/has/have”. If it’s not necessary then you can use a general naming convention.
<br/>
<br/>
Example:
* is_male = True<br/>

### Constants Name:
Constants are usually defined on a module level and written in all capital letters with underscores separating words.
<br/>
<br/>
Example: 
* MAX_SIZE<br/>
* TOTAL_STUDENT<br/>

### Method Name:
Method name should be written in lower case letters. For multiple word variables, the name should be in **“lower_case_with_underscores”**.
<br/>
<br/>
Example:
<br/> 
def function_name():
<br/>
....print("Hello World")
<br/>

### Package and Module Names:
Package or module name should be written in lower case letter and short. For multiple word variable the name should be in **“lower_case_with_underscores”**.
<br/>
<br/>
Example:
* module_name
* 

### Class Name:
Class names should be written in **Pascal Casing** convention.
<br/>
<br/>
Example:
* class ClassName:<br/>

### Exception Names:
Because all the exceptions should be classes, the class naming convention applies here. However, you should use the suffix “Error” while writing exception names if the exception actually is an error.
<br/>
<br/>
Example:
* AssertionError
* 

### Indentation:
Use 4 spaces per indentation level.
<br/>
<br/>
Example:
if (first_condition and second_condition):
<br/>
....executing_statement ()
<br/>
