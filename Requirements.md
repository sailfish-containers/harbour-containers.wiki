## Kernel requirements
Currently the following kernel option is required in order to use lxc containers on SailfishOS:
```
CONFIG_DEVPTS_MULTIPLE_INSTANCES=y
```
In addition '-o newinstance' mount option is required while mounting devpts.

You can check if your port currently support containers with:
```
ls -lha /dev/pts/
```
LXC enabled devices will see a **/dev/pts/ptmx** entry.
We found requirements already presents on newer sailfish's devices such as: XA2, F(X)Tec Pro1 

## SailfishOS requirements

**lxc-templates-desktop** package currently require the following dependencies from sailfishos repository:
 - lxc
 - lxc-templates

## References
 - https://unix.stackexchange.com/a/449362
 - https://unix.stackexchange.com/a/492849