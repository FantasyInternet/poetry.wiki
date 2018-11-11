Comments
--------
    ~ Line comments start with a tilde
    ` You can make block comments
      with back ticks `
    

Imports
-------
    ~ You can import functions from the outside environment (Typically JavaScript).
    ~ `import` <field> <function name> <local name> <parameters> <results>
    import "env" "sum" sum 2 1     ~ `sum` takes 2 parameters and gives 1 result.
    
    ~ You can import memory and table as well
    import_memory "env" "memory"
    import_table "env" "table"

Variables
---------
    ~ The `var` keyword declares variables in the current scope.
    ~ Local if declared inside a function, global otherwise.
    var meaning_of_life = 42

Functions
---------
    ~ Functions are declared with the `func` keyword.
    func double n
      return n * 2
    ~ note that Poetry uses significant whitespace, meaning indented lines denote a new block.

    ~ Exported functions are declared with the `export` keyword instead of `func`
    export "double" double n
      return n * 2
    ~ Memory and table can be exported to.
    export_memory "memory"
    export_table "table"

Datatypes
---------
    var myNothing = null
    var myBoolean = true
    var myNumber = 1337.42
    var myString = "Hello there,\"world\"! 🌍" ~ 'single quotes are supported as well'
    var myArray =
      "Alice"
      "Bob"
      "Charlie"
    var myObject =
      :name = "Batman"
      :age = 47
    var myBinary = binary

Property access
---------------
    ~ Properties and indexes of objects and arrays can be accessed with a number or name preceded by `:`
    myObject:name == "Batman"
    myArray:2 == "Charlie"
    ~ or you can use and expression enclosed in `[]`
    myArray[2-1] == "Bob"

Flow control
------------
    if age < 18
      print "No minors allowed!"
    elsif age < 60
      print "Come on in!"
    else
      print "Aren't you a little too old for this?"
    
    var i = 100
    while i > 0
      print "I will not text in class."
      i -= 1
    
    for friend in friends
      print "Hello "+friend+"!"

Functions calls
---------------
    ~ Functions are called quite simply by their name, followed by its parameters, separated by space.
    ~ In these examples `array_push` and `array_pop` are functions, `inbox` and `outbox` are arrays.
    array_push outbox array_pop inbox

    ~ Sometimes it might be clearer with parenthesis for each parameter.
    ~ This call is equivalent to the above.
    array_push (outbox) (array_pop (inbox))

Operators
---------
    ("42" != 42) == true ~ strict comparison of both datatype and value
    3 >= 2 ~ compare values: <, >, <=, >=
    73 + 62 * 49 == 3111 ~ not 6615 as multiplication precedes addition. (Order of operations)
    15 % 8 == 7 ~ modulus
    true && true ~ logical AND
    false || true ~ logical OR
    number += 3 ~ add and assign. Also: -=, *=, /= and %=
    number++ ~ increment by 1 (Beware that `++` and `--` operates in-place. Any var referencing the same number might be affected)

Includes
--------
    ~ Functions and globals from other source files can be included.
    include "./library.poem" lib\
    ~ `lib\` is a prefix for all functions and globals in the included file.
    ~ All functions calls starting with the prefix refer to the included file.
    lib\say_hello "World"
