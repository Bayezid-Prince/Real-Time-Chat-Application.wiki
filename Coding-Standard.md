# Coding Standards: (PHP)

Coding standards are collections of coding rules, guidelines, and best practices. Using the right one will help you write cleaner code. Here we explain why coding standards are important, so consider this your guide to finding and using coding rules and guidelines. There are few guidelines that can be followed while coding in PHP. It does reduce cognitive friction when scanning code from different authors by enumerating a shared set of rules and expectations about how to format PHP code.

##  Naming Conventions:

### Variable name:

Variable names are written in lowerCamelCase and should be not shortened beyond recognition, but rather longer if it makes their meaning clearer.

**Example:**

* $singletonObjectsRegistry
* $argumentsArray
* $aLotOfHtmlCode

### Constant names

All constant names are written in UPPERCASE. This includes true, false and null. Words can be separated by underscores.

**Example:**

* STUFF_LEVEL
* COOLNESS_FACTOR
* PATTERN_MATCH_EMAILADDRESS

### Method Name:

Must have either one of public/protected/private and abstract/final comes after them if used. static is the last modifier. One must not put any spaces before and after braces and must put a newline before curly braces. Also, must not put any whitespaces before commas in arguments, and must put one whitespace after them.

If there are too many arguments, one can put a newline after ( and write one argument per line.

**Example:**

```PHP
class ClassName
{
    abstract protected function abstractDoSomething();
    final public static function doSomething($arg1, $arg2, $arg3)
    {
        // ...
    }
}

//when too many arguments
class ClassName
{
    public function doSomething(
        TypeHint $arg1,
        $arg2,
        $arg3,
        $arg4
    ) {
        // ..
    }
}
```



### Functions:

A function is a piece of code that does a specific task. Each programming language consists of a lot of functions that do different tasks. There are two majorly used: lowercase with underscore separators and camelcase.

**Example:**

```PHP
function get_name(){
  // Do something
}

function getName(){
  // Do something
}
```

We should always keep in mind that a function should always start with a “Verb” which defines what that function is trying to do in conjunction with the name of the “Entity” being affected by this function. “Class Method” – it is simply a function but inside a class, here is how we can handle the naming convention for Class Methods:

```PHP
class User{ 
  public function delete($id){
    // Do something
  }
}

$user = new User();
$user->delete(2); // Delete the user with ID = 2
```

### Class Name:

Each class should be declared in its own file. And class names must be in “StudlyCaps”.
Private and protected properties in a class must be prefixed with a single underscore.

**Example**

```PHP
class Circle{
  public PI = 3.14;
  private $_radius; 

  private function _calculateArea(){
    return self::PI * $_radius * $_radius;
  }
}
```

### Indentation:

**Line Formatting:**
```PHP
function foo() {
  $x = 2;
  print($x);
}

function bar() {
  $y = 2
  print($y);
}
```
**Spacing:**
```PHP
$x = ($a + $b) * $c / $d + foo();
```

### Exception:

To create a custom exception handler you must create a special class with functions that can be called when an exception occurs in PHP. The class must be an extension of the exception class.
The custom exception class inherits the properties from PHP's exception class and you can add custom functions to it.

### Block Comments:

phpDoc blocks are descriptive comments that are part of the application code. They are used to describe the PHP element in the exact location in the code where the element appears. The block consists of a short description, long description, and phpDoc tags.

**Example:**
When creating a phpDoc Block comment for the following function:
```PHP
function add ($a, $b) {

    return $a + $b;

}
```
the following comment will be created:-

```PHP
**

 * Enter description here...

 *

 * @param unknown_type $a

 * @param unknown_type $b

 * @return unknown

 */
```