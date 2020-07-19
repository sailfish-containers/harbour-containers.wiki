## Kernel requirements
The following kernel option is required in order to use lxc containers on SailfishOS:
```
CONFIG_DEVPTS_MULTIPLE_INSTANCES=y
```
newer kernels (>4.4) may not have such option, in this case take a look at [#2](https://github.com/sailfish-containers/lxc-templates-desktop/issues/2).

It is possible to check if your kernel support containers with:
```
ls -lha /dev/pts/
```
LXC enabled devices should see a **/dev/pts/ptmx** entry.

Requirements are usually met out of the box on newer SailfishOS ports (android-base >= 9),
such as: Xperia XA2, Xperia X10 and F(X)Tec Pro1 

## SailfishOS requirements

**lxc-templates-desktop** package currently require the following dependencies from sailfishos repository:
 - lxc
 - lxc-templates

## References
 - https://unix.stackexchange.com/a/449362
 - https://unix.stackexchange.com/a/492849