# API

For advanced users, an idiomatic treatment of certain Unix conventions (namely stderr, stdout and exit codes); have informed the API design, which is set up using closure based hooks. Further, it is possible to use PHP-native data in the document, by using the Crayon class directly.

The working name is `crayon`.  This is a joke to suggest it gives you power comparable to Rust's Rayon. But really it just spawns a ton of scripts (thus exploiting your CPU and the OS scheduler).

It has no built in conventions for passing arguments to script(s).