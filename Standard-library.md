General value functions
-----------------------
    address_of <value>  ~ address in linear memory
    size_of <value>     ~ the byte length of the value
    datatype_of <value> ~ datatype id: 0=null, 1=boolean, 2=number, 3=string, 4=array, 5=object, 6=binary

Binary functions
----------------
    binary_string <length>                  ~ create new binary with given byte length
    binary_slice <binary> <start> <length>  ~ part of the binary as new binary
    binary_search <binary> <subbin> <start> ~ position of <subbin> or null, if not found
    binary_read <binary> <pos>              ~ byte value [0-255]
    binary_write <binary> <pos> <data>      ~ write numeric or (binary) strings to position; returns null

String functions
----------------
    string_length <string>                  ~ length in characters
    string_slice <string> <start> <length>
    string_search <string> <substr> <start>
    string_lower <string>                   ~ convert to lower case and return new string
    string_upper <string>                   ~ convert to upper case and return new string
    string_split <string> <seperator>       ~ split string into an array of substrings
    char <code_point>                       ~ create character from unicode code point
    char_code <string> [<pos>]              ~ get unicode code point from character

Array functions
---------------
    array_length <array>                 ~ number of elements in array
    array_insert <array> <index> <value> ~ insert value into array; returns inserted value
    array_remove <array> <index>         ~ remove value from array; returns removed value
    array_push <array> <value>           ~ add value to end of array; returns inserted value
    array_pop <array>                    ~ remove value from end of array; returns removed value
    array_unshift <array> <value>        ~ add value to beginning of array; returns inserted value
    array_shift <array>                  ~ remove value from beginning of array; returns removed value
    array_search <array> <value> <start>
    array_slice <array> <start> <length>
    array_splice <array> <start> <delete> <replace>
    array_sort <array>                   ~ returns new sorted array
    array_join <array> <glue>            ~ concatenate all values into one big string
    range <start> <end> <step>           ~ generate array with numbers from <start> up to (but not including) <end>

Object functions
----------------
    object_keys <object>   ~ array of object properties
    object_values <object> ~ array of object values

JSON
----
    json_encode <value>
    json_decode <json_string>

Math functions
--------------
    abs <number>
    ceil <number>
    floor <number>
    nearest <number>
    sqrt <number>
    min <number1> <number2>
    max <number1> <number2>
