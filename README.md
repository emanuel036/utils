# Vehicle Diagnostics Utils

Utility scripts for automotive embedded systems: CAN bus operations, remote device management, and debugging.

## Prerequisites

**System:** Linux with CAN interface support, sudo privileges

**Install dependencies:**
```bash
sudo apt install iproute2 can-utils openssh-client telnet python3-tk
pip install opencv-python python-can pillow pexpect rich rlwrap
```

## Scripts

1. [canup](#canup)
2. [candown](#candown)
3. [drive_assist_debugger](#drive_assist_debugger)
4. [remote-grizzly](#remote-grizzly)
5. [telup](#telup)

### canup
Brings up CAN interface `can0`.
- bitrate: 500k
- loopback: enabled

Usage: `canup`

### candown
Brings down CAN interface.

Usage: `candown`

### drive_assist_debugger
GUI combining CAN message injection with live video feed from `/dev/video6`.  
Usage: `drive_assist_debugger`  
Auto-configures `can0` if needed

### remote-grizzly
SSH tool for Grizzly devices with menu-driven shell and CAN capture controls  
Usage: `remote-grizzly <port1> [port2 ...]`  
Complete environment setup available in [Remote access to Grizzly](https://pltsci.atlassian.net/wiki/spaces/VP1/pages/4520444299/Remote+access+to+Grizzly)

**Available actions:**
1. Connect to shell
2. Start CAN capture
3. Get cantrace files
4. Check capture status
5. Stop capture and clean

### telup
Telnet client with auto-reconnection and command history  
Usage: `telup [1|2]`

