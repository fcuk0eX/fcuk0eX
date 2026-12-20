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
- The fixed build has not yet been tested on hardware. Joining a network still needs work in the driver's cfg80211 layer (authenticate and associate are not implemented there yet).

## Services

I do network installs and small IT support for home and small office setups, under FOETS.TECH. Linux and terminal work is my main focus.

## Contact

Email and LinkedIn are listed on my GitHub profile.
