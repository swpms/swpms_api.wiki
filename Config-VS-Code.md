## Export Command

Create an environment variable for XDEBUG_CONFIG and set the value to 'idekey=VSCODE'
This is a more permanent solution for setting terminal environment variables:

1. open ~/.bashrc or ~/.zshrc.
2. insert the line export XDEBUG_CONFIG="idekey=VSCODE".
3. save and close the file.
4. run source ~/.bashrc or source ~/.zshrc to pick up your changes.

## Xdebug config
```
[xdebug]
zend_extension         	= "php_xdebug.dll"
xdebug.profiler_enable	= 1
xdebug.default_enable	= 1
xdebug.remote_enable	= 1
xdebug.remote_handler	= dbgp
xdebug.remote_host      = localhost
xdebug.remote_port      = 9000
xdebug.remote_autostart	= 1
```