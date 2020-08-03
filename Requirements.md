## Kernel requirements
According to [linuxcontainers.org](https://linuxcontainers.org/lxc/getting-started/), Linux kernel >= 3.8 is required, in addition some kernel's options need to be enabled.

Kernel requirements are usually met out of the box on newer SailfishOS ports (android-base >= 9),
such as: Xperia XA2, Xperia X10 and F(X)Tec Pro1 

Once lxc's package is installed, it is possible to check the current kernel for lxc support using lxc-checkconfig:
```
# lxc-checkconfig
```
if something is reported  as "required" on lxc-checkconfig then you need to recompile your device's kernel including the required options.

newer kernels (>4.4) may not have:
```
CONFIG_DEVPTS_MULTIPLE_INSTANCES=y
```
in this case take a look at [#2](https://github.com/sailfish-containers/lxc-templates-desktop/issues/2).

## SailfishOS requirements

**lxc-templates-desktop** package currently require the following dependencies from sailfishos repository:
 - lxc
 - lxc-templates

## Useful links
 -  [sailfish's wiki - "Sailfish X Build and Flash"](https://sailfishos.org/wiki/Sailfish_X_Build_and_Flash).

## References
 - https://unix.stackexchange.com/a/449362
 - https://unix.stackexchange.com/a/492849