
## Visual Studio 2008 (and newer)

1. Download [latest source code](https://github.com/IronScheme/IronScheme/).
2. Open the IronScheme2008 solution (IronScheme2008.sln)
3. Let the conversion process take place if required
4. Set the startup project as IronScheme.Console
5. Optionally, set the solution profile as Release
6. Compile solution and run/debug

## Project Descriptions

**IronScheme**

 This is main runtime and compiler library.
 See below for what procedures are still implemented in C#.

**IronScheme.Closures**

 This is a support library for Callable. 
 Modified to emit tail calls.

**IronScheme.Console**

 Contains the entrypoint to IronScheme. 
 Also contains all the Scheme source.

**Microsoft.Scripting**

 The Microsoft DLR library. 
 Compiler support.

### Procedures implemented in C#

**(rnrs base)**

apply [1][7]<br>
call-with-current-continuation/call/cc [1]<br>
call-with-values [1][7]<br>
car [7]<br>
cdr [7]<br>
cons [7]<br>
eq? [7]<br>
eqv? [7]<br>
list [7]<br>
not [7]<br>
null? [7]<br>
pair? [7]<br>
string-&gt;number [7]<br>
vector [7]

**(rnrs io simple)**

eof-object<br>
eof-object?<br>
read [7]

**(rnrs hashtables)**

hashtable-entries [6]

**(rnrs io ports)**

bytevector-&gt;string<br>
eof-object<br>
eof-object?<br>
open-file-input/output-port<br>
open-file-output-port<br>
string-&gt;bytevector<br>

**(rnrs conditions)**

condition-accessor [3]<br>
condition-predicate [3]<br>
simple-conditions

**(rnrs records inspection)**

record-rtd<br>
record?

**(rnrs records procedural)**

make-record-constructor-descriptor<br>
make-record-type-descriptor<br>
record-constructor [3]

**Notes**

[1] accepts a procedure as an argument, meant to be called<br>
[2] calls a scheme procedure internally<br>
[3] returns a scheme procedure<br>
[6] returns multiple values<br>
[7] optimized builtin<br>
