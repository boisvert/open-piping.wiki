# Open piping: lowering the barriers to data science

Try the  [application](http://boisvertwv.cluster021.hosting.ovh.net/openpiping)

This project is a system of "pipes" - of graphical functional programming for SOA and data processing applications.

Its purpose is to have a graphical tool that can prolong the availability of Open data and services with an Open system for user-defined processes. Such a system would have to be at once:
- Open
- Interoperable
- Easy to use
- With resulting processes easy to deploy

These characteristics ensuring that users can take control of the processes they want to operate on data.

An end-user will program a service by defining a function in a visual functional language. The language offers access to a set of pre-defined primitives, which at once define the primary graphical elements available to the end-user, provide basic access to processing capabilities, and limit that access to a chosen set.

The user's visually-defined function is translated into an s-expression in JSON. The s-expression can be compiled into an executable function in any number of languages, provided that calls to the primitive functions can be defined and securely executed. Currently this project demonstrates the compilation from the s-expression to JavaScript, but multiple environments common on web server and clients are considered - e.g. jquery, php, node.js, etc. Once compiled, the resulting process can be executed, but could also be deployed in new systems.

This architecture has several advantages:
- Limits to processing capabilities are not inherent to the language used, but instead to the environment in which the functions are deployed, for example by setting a processing time limit.
- The execution environment is sand-boxed by the set of pre-defined functions, ensuring the security of remote execution.
- The visual language is not tightly coupled to the execution environment, but instead produces a function definition in an open syntax. Work to the visual interface, to the language, and to the execution environment is independent.

The tools so far allows the user to define a function, then traverses the resulting tree to produce an s-expression. The s-expression is compiled in javascript and you can run the resulting code, alerting the result. A set of test s-expressions is provided to test the compilation. Functions defined are a small set of mathematical and logic primitives: plus, minus, times, lt (for less than), pythagoras, sqrt, plus if for conditional and defun for new functions. It is limited in many ways, being a proof of concept. The issues page shows some problems under consideration.
