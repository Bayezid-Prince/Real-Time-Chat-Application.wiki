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

**Example:**

```PHP
class ClassName
{
    abstract protected function abstractDoSomething();
    final public static function doSomething($arg1, $arg2, $arg3)
    {
        // ...
    }
}```


_If there are too many arguments, one can put a newline after ( and write one argument per line. In this case, can’t write multiple variables on one line. Also, should write ) and { on the same line, separated by whitespace._


```php
class ClassName
{
    public function doSomething(
        TypeHint $arg1,
        $arg2,
        $arg3,
        $arg4
    ) {
        // ...
    }
}```
