The functional blocks, and the details needed to make them available in the graphical user interface, are defined in `functions.json`. Here is an example:

    {
        "gui": {
            "Number value": {"args": 0, "blockCode":"<form><input type='text' /><form>", "getExp": "var inpt = block.find('form > input')[0]; return Number(inpt.value);"},
            "plus": {"args": 2},
            "sqrt": {"args":1},
            "if": {"args":3}
        },
        "js": {
            "plus": {"args": "a,b", "body": "return a+b;"},
            "pythagoras": {"args": "a,b", "body": "return sqrt(a*a+b*b);", "requires":["sqrt"]},
            "sqrt": {"args":"a", "body": "return Math.sqrt(a);"}
        }
    }

## File notation
The file notation is explained below.

    {
        "gui": ...
        "js": ...
    }

* `gui`lists the blocks the user can drag and drop
* `js` gives the JavaScript code for the functions defined by each block. More languages are planned, but only JavaScript is implemented at present

## GUI blocks
The `"gui":` elements are defined as follows:

    "gui": {
        <block name>: {
            "args": <number-of-arguments>,
How many arguments in the function = how many in-points for the block  

            "blockCode": <HTML snippet>,
The optional HTML code used to display the block. By default, the block's name is used  

            "getExp": <JQuery expression>,
The optional expression computes and returns the value for the block to be used in the s-expression; by default, the block name is used.

            }
    }

## JavaScript
The `"js":` element is detailed here:

    js: {
        <block name>: {
            "args": <argument names list>
e.g. `"a,b"` - as in the language; used to make the function in the target language

            "body": <body of function>
e.g. `"return a+b"`; as in the language.

            "requires": <list of required functions>

Optional pre-requisite functions needed to define the current one. e.g. `["sqrt", "plus"]`; empty by default.

    }
