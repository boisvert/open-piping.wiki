# Open piping: lowering the barriers to data science

Try the  [application](http://boisvertwv.cluster021.hosting.ovh.net/openpiping)

This project is a system of "pipes" - of graphical functional programming for SOA and data processing applications.

![How it works](http://boisvertwv.cluster021.hosting.ovh.net/openpiping/open-piping-principle.png)

Its purpose is to have, with the availability of Open data and services with an Open system for user-defined processes. We are working to ensure the system be at once:
- Open
- Interoperable
- Easy to use
- With resulting processes easy to deploy

These characteristics ensure that users are able to take control of the processes they want to operate on data.

An end-user will program a service by defining a function visually. The visual language offers access to a set of pre-defined primitives, which at once define the primary graphical elements available to the end-user, provide basic access to processing capabilities, and limit, for security, that access to a chosen set.

The user's visually-defined function is translated into an s-expression in JSON. The s-expression can be compiled into an executable function in any number of languages, so long as the primitive functions can be supported and securely executed. Currently the project demonstrates the compilation from the s-expression to JavaScript, but multiple environments common on web server and clients are considered - e.g. jquery, php, node.js, etc. Once compiled, the resulting process can be executed, but could also be deployed in new systems.

This architecture has several advantages:
- Limits to processing capabilities are not inherent to the language used, but instead to the environment in which the functions are deployed, for example by limiting processing time or network bandwidth.
- The execution environment is sand-boxed by the set of pre-defined functions, ensuring the security of remote execution.
- The visual language is not tightly coupled to the execution environment, but instead produces a function definition in an open syntax. Work to the visual interface, to the language, and to the execution environment is independent.

So far, the tools let its user define functions, then traverses the resulting tree to produce the corresponding s-expression. The s-expression is compiled in javascript and the user can run the resulting code, alerting the result. A set of test s-expressions is provided to test the compilation. Functions defined are a small set of mathematical and logic primitives: the four arithmetic operations, conditionals, numerical comparison, boolean operations, some type checking, and means to define new functions. It remains a proof of concept, limited in many ways. The issues page shows some problems under consideration.
