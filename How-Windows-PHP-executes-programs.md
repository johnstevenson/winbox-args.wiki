Most of the PHP program execution functions (`exec` `shell_exec` `passthru` etc) pass the command to be invoked through _cmd.exe_, which is the Windows command interpreter. The only case where this might not happen is when calling [proc_open](#proc_open).

## cmd.exe
PHP calls one of the [CreateProcess](https://msdn.microsoft.com/en-us/library/windows/desktop/ms682425(v=vs.85).aspx) functions, with the following `lpCommandLine` parameter:

`cmd.exe /c "command"`

The `/c` option tells _cmd.exe_ to carry out the specified _command_ and then terminate. Note that PHP encloses _command_ in double-quotes, which ensures that its contents will be preserved. See [How cmd.exe extracts a command](https://github.com/johnstevenson/winbox-args/wiki/How-cmd.exe-extracts-a-command).

## proc_open
_cmd.exe_ is used by default, as described above, except that it **does not enclose** _command_ in double-quotes in versions below PHP 8. A program can be executed directly by setting the `bypass_shell` option to true.