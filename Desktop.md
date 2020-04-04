<del>**lxc-templates-desktop** includes</del> [harbour-containers](https://github.com/sailfish-containers/harbour-Containers) includes some scripts meant to setup and start a desktop session inside a container. These scripts can be found on guest's /mnt/guest directory, currently only debian based systems are supported (debian,ubuntu,mint,kali,devuan).

## Setup desktop

this script is meant to help configuring network and xfce4 environment on containers

```
# lxc-attach -n mycontainer /mnt/guest/setup_desktop.sh
```

note: a patched version of Xwayland is required in order to get touch screen working on desktops, setup_desktop.sh will automatically download it from https://github.com/sailfish-containers/xserver/releases

## Start desktop

desktop sessions requires a qxcompositor's display socket inside /run/display/ directory, named "**wayland-container-[ID]**", to create it you can use:

```
# qxcompositor --wayland-socket-name ../../display/wayland-container-0 &
```

then it is possible to start a desktop passing the wayland display's id (in this case 0) as follows

```
# lxc-attach -n mycontainer /mnt/guest/start_desktop.sh 0
```