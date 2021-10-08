# General
Many thanks to the authors of the articles listed below, whose work has been invaluable when researching this subject.

## Microsoft
* [Parsing C++ Command-Line Arguments](https://docs.microsoft.com/en-us/cpp/cpp/main-function-command-line-args)
* [CommandLineToArgvW function](https://docs.microsoft.com/en-us/windows/win32/api/shellapi/nf-shellapi-commandlinetoargvw)
* [What’s up with the strange treatment of quotation marks and backslashes by CommandLineToArgvW](https://devblogs.microsoft.com/oldnewthing/20100917-00/?p=12833)
* [Everyone quotes command line arguments the wrong way](https://blogs.msdn.microsoft.com/twistylittlepassagesallalike/2011/04/23/everyone-quotes-command-line-arguments-the-wrong-way/)
* [Runtime argv parsing](https://github.com/johnstevenson/winbox-args/wiki/Runtime-argv-parsing) `parse_cmdline` source code.

## Others
* [Everything You Need to Know About Command Lines for Windows Programs](http://www.windowsinspired.com/the-correct-way-to-quote-command-line-arguments/)
* [A Better Way To Understand Quoting and Escaping of Windows Command Line Arguments](http://www.windowsinspired.com/understanding-the-command-line-string-and-arguments-received-by-a-windows-program/)
* [How a Windows Program Splits Its Command Line Into Individual Arguments](http://www.windowsinspired.com/how-a-windows-programs-splits-its-command-line-into-individual-arguments/)

The above three articles are part of an excellent series and include diagrams and sample programs.

* [How Command Line Parameters Are Parsed](http://www.daviddeley.com/autohotkey/parameters/parameters.htm)
* [How does the Windows Command Interpreter (CMD.EXE) parse scripts?](http://stackoverflow.com/questions/4094699/how-does-the-windows-command-interpreter-cmd-exe-parse-scripts/4095133#4095133)
* [How can I escape an exclamation mark ! in cmd scripts?](http://stackoverflow.com/questions/3288552/how-can-i-escape-an-exclamation-mark-in-cmd-scripts/3288632#3288632)

# PHP
## Documentation
* [Program Execution ](http://php.net/manual/en/book.exec.php)
* [Execution Operators](http://php.net/manual/en/language.operators.execution.php)

## Source Code
* [ext/standard/exec.c](https://github.com/php/php-src/blob/master/ext/standard/exec.c) `exec`, `system`, `passthru`, `shell_exec`
* [ext/standard/file.c](https://github.com/php/php-src/blob/master/ext/standard/file.c) `popen`
* [TSRM/tsrm_win32.c](https://github.com/php/php-src/blob/master/TSRM/tsrm_win32.c) `popen_ex` (called by the above) 
* [ext/standard/proc_open.c](https://github.com/php/php-src/blob/master/ext/standard/proc_open.c) `proc_open`