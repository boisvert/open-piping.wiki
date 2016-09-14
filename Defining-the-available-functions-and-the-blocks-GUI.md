The functional blocks, and the details needed to make them available in the graphical user interface, are defined in `functions.json`. The file follows this notation:

    {
        gui: ...
        js: ...
    }

* `gui`lists the blocks the user can drag and drop
* `js` gives the JavaScript code for the functions defined by each block. More languages are planned, but only JavaScript is implemented at present

More about gui:

    gui: {
        <block name>: {
            "args": <number-of-arguments>,
How many arguments in the function = how many in-points for the block  

            optional "blockCode": <some HTML code for the block>
The code used to display the block; by default, the block name is used  

            optional "getExp": <a JQuery expression which returns the value for the block to form the s-expression>`  
The s-expression is made by finding the expression for each block and traversing the block structure; by default, the block name is used  

            }
    }

More about js:

`js: {`  
    `<block name>: {`  
        `"args": <argument names list> // e.g. "a,b" - as in the language - used to make the function in the target language`  
        `"body": <body of function> // e.g. "return a+b" - as in the language...`  
        `optional "requires": <list of required functions> // e.g. ["sqrt", "plus"]`  
                                                          `// - pre-requisite functions needed to define the current one`  
                                                          `// by default, there are no prerequisites (empty list)`
`}`  


`{`  
    `"gui": {`  
        `"Number value": {"args": 0, "blockCode":"<form><input type='text' /><form>", "getExp": "var inpt = block.find('form > input')[0]; return Number(inpt.value);"},`  
        `"plus": {"args": 2},`  
        `"minus":{"args": 2},`  
        `"times": {"args": 2},`  
        `"lt": {"args": 2},`  
        `"pythagoras": {"args": 2},`  
        `"sqrt": {"args":1},`  
        `"if": {"args":3}`  
    `},`  
    `"js": {`  
        `"plus": {"args": "a,b", "body": "return a+b;"},`  
        `"minus": {"args": "a,b", "body": "return a-b;"},`  
        `"times": {"args": "a,b", "body": "return a*b;"},`  
        `"lt": {"args": "a,b", "body": "return a<b;"},`  
        `"pythagoras": {"args": "a,b", "body": "return sqrt(a*a+b*b);", "requires":["sqrt"]},`  
        `"sqrt": {"args":"a", "body": "return Math.sqrt(a);"}`  
    `}`  
`}`  

