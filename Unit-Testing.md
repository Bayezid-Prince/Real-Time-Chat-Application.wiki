## PHP Unit Test Module

# Overview:

PHPUnit is a framework that creates a test suite for testing functions and classes. One of the rules of XP is to test small software components as often and early as possible. It is an effective way for the tester to not fix bugs and errors in the API while setting up and testing larger applications that depend on the class. While unit testing is one of the fundamental rules in XP, testers don't have to switch to XP to benefit from PHPUnit. PHPUnit stands alone as a good tool for testing classes or a set of functions and will ease your development cycle and help you to avoid endless debug sessions.

# Work routine:

Normally, you would write a class, do some unsystematic tests using echo() or var_dump(). After this, you use the class in your application and hope everything is ok. To benefit from PHPUnit you should rethink the flow. The best way is to do this:

1. Create a class.

2. Create a test suite.

3. Implement the class.

4. Run the test suite.

5. Fix any error or failures and run the test again.

It is an easy and effective way. Creating the test suite using PHPUnit needs only a few minutes and running the test suite only seconds.

# Design a class:

Let's start with a small example: a string class. First, we create a bunch of functions declarations to work on a string:

—- string.php —-

```
<?php
class String
{
 //contains the internal data
 var $data;

 // constructor
 function String($data) {
 $this->data = $data;
 }
 // creates a deep copy of the string object
 function copy() {
  }

  // adds another string object to this class
  function add($string) {
  }

 // returns the formated string
 function toString($format) {
  }
  }
  ?>
```