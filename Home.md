# Scheme help

## Tutorials

- [Getting started with R6RS and IronScheme](./Getting-Started)
- [Introduction to IronScheme](./Playing-with-IronScheme)

## R6RS

- [R6RS Home Page](http://www.r6rs.org/)
- [Revised 6th Report on the Algorithmic Language Scheme](http://www.r6rs.org/final/html/r6rs/r6rs.html)
- [Revised 6th Report on the Algorithmic Language Scheme - Standard Libraries](http://www.r6rs.org/final/html/r6rs-lib/r6rs-lib.html)

## SRFI

- [Final Scheme Requests for Implementation](https://srfi.schemers.org/?statuses=final)

## General

- [The Scheme Programming Language - Fourth Edition](https://www.scheme.com/tspl4/) (new)
- [How to Use Scheme](https://htus.org/Book/2001-11-13/)
- [Structure and Interpretation of Computer Programs](https://mitpress.mit.edu/sicp/full-text/book/book.html)
- [How to Design Programs/2e](https://htdp.org/2020-8-1/Book/index.html)
- [Teach Yourself Scheme in Fixnum Days](http://ds26gte.github.io/tyscheme/index.html)
- [Programming Languages: Application and Interpretation](http://cs.brown.edu/~sk/Publications/Books/ProgLangs/)
- [Functional Programming in Scheme](http://people.cs.aau.dk/~normark/prog3-03/html/notes/theme-index.html)
- [The Adventures of a Pythonista in Schemeland](https://www.artima.com/weblogs/viewpost.jsp?thread=251474)
- [Programming Praxis](https://programmingpraxis.com/)

## Editors/IDE's

- [IronScheme Visual Studio 2008 Integration](./IronScheme-Visual-Studio-2008-Integration)
- [xacc.ide](./xacc-ide)
- [Emacs](http://ftp.gnu.org/pub/gnu/emacs/windows)
- [Eclipse 3.2](http://archive.eclipse.org/eclipse/downloads/drops/R-3.2.2-200702121330/index.php) with [SchemeWay](https://sourceforge.net/projects/schemeway/) addon
- VIM
- [DrScheme](https://plt-scheme.org/)

## .NET interoperability

### Common .NET type system

- [Types used in IronScheme](./Types)

### Using IronScheme from .NET

- [Embedding IronScheme in .NET apps](./EmbedIronScheme)
- [Using IronScheme's extension methods](./ExtensionMethods)
- [Using IronScheme via remoting](./Remoting)

### Using .NET from IronScheme

- [Syntactic interface](./clr-syntax)

## Additional features in the (ironscheme) library

- [(ironscheme) macros](./Macros)
- [(ironscheme) procedures](./Procedures)

## Running IronScheme

- [Running IronScheme](./RunningIronScheme)
- [Command line options](./CommandLineOptions)
- [Debugging](./Debugging)
- [Running the webserver](./Running-the-webserver)

## Developing IronScheme

- [Building the C# source](./BuildCSharp)
- [Building the Scheme source](./BuildScheme)

## Known limitations

- call/cc does not support reifying continuations, iow the continuation must be called from the dynamic extent. Similar to<br>[Racket's call/ec](https://docs.racket-lang.org/reference/cont.html#%28def%2E_%28%28quote._~23~25kernel%29%2E_call-with-escape-continuation%29%29)
- due to above, multiple values are simulated and becomes a first class object
- Unicode code points larger than 0xffff are not supported (known as surrogate pairs in .NET)

## Ideas for implementation

- [Library packages/containers](./library-package)
- [.NET 4.0 integration](./net_dynamic)
- [CPS Conversion](http://mumble.net/~campbell/darcs/cps-generator/)
- Structures for a statically typed Scheme

## Other

- [Compilation transformation](./Compilation-transformation)
