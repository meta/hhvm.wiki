HHVM is an open-source virtual machine designed for executing programs written in [Hack](http://docs.hhvm.com/hack/) and [PHP 5 and 7](http://php.net). HHVM uses a just-in-time compilation approach to achieve superior performance while maintaining the flexibility and ease of use that PHP developers are accustomed to (dynamic features like eval(), rapid run-edit-debug cycle, etc). HHVM is used by Facebook to serve billions of web requests per day.

- [Getting Started](http://docs.hhvm.com/hhvm/getting-started/getting-started)
- [Installing Packages for HHVM](http://docs.hhvm.com/hhvm/installation/introduction)
- [Building HHVM](http://docs.hhvm.com/hhvm/installation/building-from-source)
- [IDE Plugins](http://docs.hhvm.com/hack/typechecker/editors)
- [Extensions](http://docs.hhvm.com/hhvm/extensions/introduction)

For general discussion and the latest news about HHVM, check out [hhvm.com](http://hhvm.com/) and our [Facebook page](http://www.facebook.com/hphp).

If you would like to report a bug or are having difficulty using HHVM, find us in the #hhvm chat room on freenode or open a [github issue](https://github.com/facebook/hhvm/issues). We are also happy to review and take [code contributions](https://github.com/facebook/hhvm/pulls).

## Why HHVM

One of the explicit design goals of HHVM was the ability to continue writing complex logic directly within PHP. Companies with large PHP codebases will generally rewrite their complex functionality directly as PHP extensions in either C or C++. Doing so ends up reducing the number of people who are able to work on the company's entire codebase. By keeping this logic in PHP, Facebook is able to move fast and maintain a high number of engineers who are able to work across the entire codebase.

The wiki content is licensed under [Creative Commons Attribution-ShareAlike License](http://creativecommons.org/licenses/by-sa/3.0/)