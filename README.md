# Yasin Jones

Linux, terminal and driver work. I build, debug and fix systems from the command line, and I write the scripts and tools that keep them running.

## What I work on

- Linux desktop and laptop setup, from kernel headers and drivers to shell tooling
- Porting out-of-tree Wi-Fi drivers to newer kernels, with build logs and reproducible steps
- Local network setup: routers, VLANs, VPN and monitoring
- Small automation tools in Python and Bash, kept simple enough to read and run

## Current project

[88x2bu fork](https://github.com/fcuk0eX/88x2bu-20210702) for the Realtek RTL8822BU Wi-Fi adapter.

- Kernel 7.2 build fixes on branch `fix/parse-qualified-bounds`
- The module builds with GCC 16 against 7.2.15 headers and produces a loadable `.ko`
- Tested on Kali Linux (kernel 7.2.15) with a Realtek RTL8822BU adapter. The module loads, joins a 5 GHz network, passes traffic, and runs monitor mode and packet injection on 2.4 and 5 GHz.
- Joining needs `driver_param=force_connect_cmd=1` in the wpa_supplicant config, because the driver implements the connect command but not authenticate and associate. The fork README has the details.

## Services

I do network installs and small IT support for home and small office setups, under FOETS.TECH. Linux and terminal work is my main focus.

