This FAQ is for [contributors](https://github.com/facebook/hhvm/wiki/FAQ#contributors). The HHVM [general](http://docs.hhvm.com/hhvm/FAQ/faq#general) and [user](http://docs.hhvm.com/hhvm/FAQ/faq#users) FAQ are on the official Hack and HHVM docs site.

# Contributors

### How do I contribute to HHVM?

> We are trying to make [contributing to HHVM](https://github.com/facebook/hhvm/blob/master/README.md#contributing) as painless as possible.


### What is the HHVM team currently working on?

> The HHVM teams is currently working on two primary areas: performance and parity. HHVM performance is a continuous effort given Facebook's scale. Parity and compatibility has become an extremely high priority for the HHVM team. Tactically, parity currently consists of [ensuring that HHVM does not fail when running many of the popular PHP frameworks](http://www.hhvm.com/blog/875/wow-hhvm-is-fast-too-bad-it-doesnt-run-my-code).

### I want to port extensions to HHVM. How do I do that?

### Where are ported extensions located in the codebase?

> Depending on whether the extensions are written in C++ or PHP, ported extensions can be found in [`/hphp/runtime/ext`](https://github.com/facebook/hhvm/tree/master/hphp/runtime/ext) or [`hphp/system/php`](https://github.com/facebook/hhvm/tree/master/hphp/system/php), respectively.

### What is the process for committing code to HHVM?

> Code is committed to HHVM via [pull requests](https://github.com/facebook/hhvm/pulls). After you provide a pull request, it gets imported into [Phabricator](https://reviews.facebook.net) and the HHVM team will review the changes and either accept the diff or ask for further updates or clarifications. Once the pull request is accepted, it is pushed and landed into the HHVM source base. 

> We are looking to see if it is possible to make this process more direct moving forward.

### How do I test code that I write for HHVM?

> Tests are written in the same format as Zend PHP. 

> * One `.php` file containing the test ([example](https://github.com/facebook/hhvm/blob/master/hphp/test/quick/traits.php))
> * One of a `.php.expect`, `.php.expectf`, or `.php.expectregex` file ([example](https://github.com/facebook/hhvm/blob/master/hphp/test/quick/traits.php.expect))

> A test is generally put in the `hphp/test/slow` directory and run with the test runner script `hphp/test/run` (e.g., `hphp/test/run/ test/slow` runs all the tests in the slow directory).

> See the [test readme](https://github.com/facebook/hhvm/blob/master/hphp/test/README.md) for further information.

### How to attach GDB to the HHVM Server process?

> Prepend `gdb --args` to your `hhvm` start command, e.g.

> $ gdb --args /usr/local/etc/dev/hhvm/hphp/hhvm/hhvm --mode server -vServer.Type=fastcgi -vServer.Port=9000

### Where are the technical specifications for the HHVM runtime (e.g., bytecode spec)?

> All of the HHVM technical specifications are located in the [`hphp/doc`](https://github.com/facebook/hhvm/tree/master/hphp/doc) directory. Some specifications of interest are:

> * [Command line options when running hhvm](https://github.com/facebook/hhvm/blob/master/hphp/doc/command.compiled)
> * [Options for HHVM when running a program](https://github.com/facebook/hhvm/blob/master/hphp/doc/options.compiled)
> * [Bytecode specification](https://github.com/facebook/hhvm/blob/master/hphp/doc/bytecode.specification)

### I need a feature, but don't know how to implement it? What can I do to get this feature into HHVM?
>Please [submit an issue](https://github.com/facebook/hhvm/wiki/How-to-Report-Issues). HHVM team or someone
>else might want to implement it, if the feature is reasonable and the implementation is good enough,
>it could mostly be merged. 