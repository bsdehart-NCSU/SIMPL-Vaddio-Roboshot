# **RoboSHOT Camera Comprehensive Command Reference**

**Version:** 1.0 (Based on provided manuals)  
**Date:** 2025-10-29  
**Purpose:** This document consolidates programming and control commands (IP/Telnet and Serial/RS-232) for various Vaddio RoboSHOT and PrimeSHOT camera models based on the provided manuals. It aims to provide a singular reference for integrators, programmers, and AI agents.  
**Note:** Commands and compatible models are listed based *only* on the information extracted from the following manuals. This command set appears to be largely universal across these models, with specific exceptions noted on individual commands.  
**Included Manuals:**

* 411-0000-30 Rev E RoboSHOT USB Complete Manual  
* 411-0002-30 Rev E ConferenceSHOT 10 Complete Manual  
* 411-0003-30 Rev F RoboSHOT HDBT Complete Manual  
* 411-0003-30 Rev G RoboSHOT 4K HDBT Complete Manual  
* 411-0016-30 Rev B RoboSHOT IW Complete Manual  
* 411-0022-30 Rev D PrimeSHOT HDMI Complete Manual  
* 411-0025-30 Rev D RoboSHOT CAT-5 Complete Manual  
* 411-0026-30 Rev E RoboSHOT HDMI Complete Manual  
* 411-0027-30 Rev C RoboSHOT HD-SDI and SDI Complete Manual  
* 411-0028-30 Rev C RoboSHOT 20 UHD and 40 UHD Complete Manual  
* 411-0038-30 Rev B RoboSHOT NDI Complete Manual  
* 411-0041-35 Rev D EasyIP System Complete Manual  
* 411-0049-30 Rev B RoboFLIP-4K Integrators-Complete-Guide

**Compatible Models (Based on provided manuals):**

* **RoboSHOT USB:** 12 USB, 12E USB, 30E USB  
* **RoboSHOT HDBT:** 12 HDBT, 30 HDBT, 12E HDBT, 30E HDBT  
* **RoboSHOT 4K HDBT:** 4K 12E HDBT, 4K 30E HDBT  
* **RoboSHOT CAT-5:** 12, 30, 12E, 30E  
* **RoboSHOT HDMI:** 12 HDMI, 30 HDMI, 12E HDMI, 30E HDMI  
* **RoboSHOT SDI:** 12 HD-SDI, 30 HD-SDI, 12E SDI, 30E SDI  
* **RoboSHOT UHD:** 20 UHD, 40 UHD  
* **RoboSHOT NDI:** 12E NDI, 30E NDI  
* **RoboFLIP:** RoboFLIP 4K HDBT  
* **EasyIP:** EasyIP 10, EasyIP 20  
* **Other:** RoboSHOT IW, ConferenceSHOT 10, PrimeSHOT 10 HDMI, PrimeSHOT 20 HDMI

## **IP / Telnet Commands (Port 23\)**

**General Notes:**

* Requires Admin login. Default password: password (some models may require this to be set on first use).  
* Commands are case-sensitive.  
* Command lines terminate with a carriage return.  
* Use ? after a command or partial command to see available options/syntax.  
* Success Response: OK followed by \> prompt.  
* Error Response: Syntax error: Unknown or incomplete command or specific error messages.

### **Commands**

1. **camera home**  
   * **Description:** Moves the camera to its defined home position.  
   * **Syntax:** camera home  
   * **Parameters:** None  
   * **Example:**  
     \> camera home  
     OK  
     \>

   * **Responses:**  
     * OK  
2. **camera pan**  
   * **Description:** Controls horizontal camera movement.  
   * **Syntax:** camera pan {left \[\<speed\>\] | right \[\<speed\>\] | stop | get | set \<position\> \[\<speed\>\] \[no\_wait\]}  
   * **Parameters:**  
     * left: Move camera left.  
     * right: Move camera right.  
     * \<speed\> (Optional): Integer from 1 (slow) to 24 (fast). Default: 12\.  
     * stop: Stop horizontal movement.  
     * get: Returns current pan position in degrees (e.g., approx. \-150.00 to \+150.00 or \-160.00 to \+160.00).  
     * set \<position\>: Move to absolute pan position (degrees, floating point).  
     * no\_wait (Optional, only with set): Command returns immediately while movement is in progress.  
   * **Examples:**  
     \> camera pan left 10  
     OK  
     \>

     \> camera pan set 45.5  
     OK  
     \>

     \> camera pan get  
     pan: 45.50  
     OK  
     \>

     \> camera pan stop  
     OK  
     \>

   * **Responses:**  
     * OK  
     * pan: \<value\> (for get)  
     * Error message if \<position\> is out of range.  
3. **camera tilt**  
   * **Description:** Controls vertical camera movement.  
   * **Syntax:** camera tilt {up \[\<speed\>\] | down \[\<speed\>\] | stop | get | set \<position\> \[\<speed\>\] \[no\_wait\]}  
   * **Parameters:**  
     * up: Move camera up.  
     * down: Move camera down.  
     * \<speed\> (Optional): Integer from 1 (slow) to 20 (fast). Default: 10\.  
     * stop: Stop vertical movement.  
     * get: Returns current tilt position in degrees (approx. \-30.00 to \+90.00). Inverted range if Image Flip is ON.  
     * set \<position\>: Move to absolute tilt position (degrees, floating point).  
     * no\_wait (Optional, only with set): Command returns immediately while movement is in progress.  
   * **Examples:**  
     \> camera tilt up 15  
     OK  
     \>

     \> camera tilt set \-10.0  
     OK  
     \>

     \> camera tilt get  
     tilt: \-10.00  
     OK  
     \>

     \> camera tilt stop  
     OK  
     \>

   * **Responses:**  
     * OK  
     * tilt: \<value\> (for get)  
     * Error message if \<position\> is out of range.  
4. **camera zoom**  
   * **Description:** Controls camera zoom level.  
   * **Syntax:** camera zoom {in \[\<speed\>\] | out \[\<speed\>\] | stop | get | set \<position\> \[\<speed\>\] \[no\_wait\]}  
   * **Parameters:**  
     * in: Zoom in (telephoto).  
     * out: Zoom out (wide).  
     * \<speed\> (Optional): Integer from 1 (slow) to 7 (fast). Default: 3\.  
     * stop: Stop zoom movement.  
     * get: Returns current zoom level (e.g., 1.00 to 10.00/12.00/20.00/30.00 depending on model).  
     * set \<position\>: Set absolute zoom level (floating point or integer).  
     * no\_wait (Optional, only with set): Command returns immediately while movement is in progress.  
   * **Examples:**  
     \> camera zoom in 5  
     OK  
     \>

     \> camera zoom set 8.5  
     OK  
     \>

     \> camera zoom get  
     zoom: 8.50  
     OK  
     \>

     \> camera zoom stop  
     OK  
     \>

   * **Responses:**  
     * OK  
     * zoom: \<value\> (for get)  
     * Error message if \<position\> is out of range.  
5. **camera ptz-position**  
   * **Description:** Sets absolute pan, tilt, and zoom position simultaneously. Movements start together.  
   * **Compatibility:** Available on ConferenceSHOT 10, PrimeSHOT 10/20 HDMI, RoboSHOT 12E/30E NDI, EasyIP 10/20, and RoboFLIP 4K. Check other models for compatibility.  
   * **Syntax:** camera ptz-position pan \<position\> tilt \<position\> zoom \<position\> \[no\_wait\]  
   * **Parameters:**  
     * pan \<position\>: Absolute pan position (degrees, floating point).  
     * tilt \<position\>: Absolute tilt position (degrees, floating point).  
     * zoom \<position\>: Absolute zoom level (floating point).  
     * no\_wait (Optional): Command returns immediately while movement is in progress.  
   * **Example:**  
     \> camera ptz-position pan \-25.0 tilt 15.0 zoom 5.0 no\_wait  
     OK  
     \>

   * **Responses:**  
     * OK  
     * Error message if any \<position\> is out of range.  
6. **camera focus**  
   * **Description:** Controls camera focus.  
   * **Syntax:** camera focus {near \[\<speed\>\] | far \[\<speed\>\] | stop | mode {get | auto | manual}}  
   * **Parameters:**  
     * near: Adjust focus nearer (Manual mode only).  
     * far: Adjust focus farther (Manual mode only).  
     * \<speed\> (Optional): Integer from 1 (slow) to 8 (fast). Default depends on model.  
     * stop: Stop focus adjustment.  
     * mode get: Returns current focus mode (auto\_focus: on or auto\_focus: off).  
     * mode auto: Set focus mode to Automatic.  
     * mode manual: Set focus mode to Manual.  
   * **Examples:**  
     \> camera focus mode manual  
     OK  
     \> camera focus near 4  
     OK  
     \>

     \> camera focus mode get  
     auto\_focus: off  
     OK  
     \>

     \> camera focus stop  
     OK  
     \>

   * **Responses:**  
     * OK  
     * auto\_focus: {on|off} (for get)  
7. **camera preset**  
   * **Description:** Recalls or stores camera presets (position, zoom, focus, optionally color settings).  
   * **Syntax:** camera preset {recall | store} \<1-16\> \[tri-sync \<1-24\>\] \[save-ccu\]  
   * **Parameters:**  
     * recall \<1-16\>: Move camera to the specified preset number.  
     * store \<1-16\>: Store the current camera state as the specified preset number.  
     * tri-sync \<1-24\> (Optional, usually with store): Use Tri-Synchronous motion at the specified speed when recalling *this* preset.  
       * **Note:** This parameter is **NOT** supported on **ConferenceSHOT 10** and **PrimeSHOT 10/20 HDMI** models.  
     * save-ccu (Optional, with store): Store the current CCU (color/lighting) settings with the preset.  
   * **Examples:**  
     \> camera preset store 5 save-ccu  
     OK  
     \>

     \> camera preset recall 5  
     OK  
     \>

     \> camera preset store 2 tri-sync 18  
     OK  
     \>

   * **Responses:**  
     * OK  
8. **camera ccu get**  
   * **Description:** Retrieves current Camera Control Unit (CCU) settings (color, exposure, image parameters).  
   * **Syntax:** camera ccu get \<param\>  
   * **Parameters:** \<param\> can be one of:  
     * all: Get all CCU parameters.  
     * auto\_white\_balance: Status (on/off).  
     * red\_gain: Value (e.g., 0-255 or 0-20).  
     * blue\_gain: Value (e.g., 0-255 or 0-20).  
     * backlight\_compensation: Status (on/off).  
     * auto\_iris: Status (on/off).  
     * iris: Value (e.g., 0-11).  
     * gain: Value (e.g., 0-11 or 1-10).  
     * detail: Value (e.g., 0-15 or 0-10).  
     * chroma: Value (e.g., 0-14 or 0-20).  
     * gamma: Value (e.g., \-64 to 64 or \-16 to 64).  
     * wide\_dynamic\_range: Status (on/off).  
   * **Example:**  
     \> camera ccu get detail  
     detail: 8  
     OK  
     \>

     \> camera ccu get all  
     auto\_iris: on  
     auto\_white\_balance: on  
     backlight\_compensation: off  
     blue\_gain: 193  
     chroma: 2  
     detail: 8  
     gain: 3  
     gamma: 4  
     iris: 11  
     red\_gain: 201  
     wide\_dynamic\_range: off  
     OK  
     \>

   * **Responses:**  
     * \<param\>: \<value\>  
     * List of all params and values (for all)  
     * OK  
9. **camera ccu set**  
   * **Description:** Sets a specific CCU parameter.  
   * **Syntax:** camera ccu set \<param\> \<value\>  
   * **Parameters:** \<param\> and \<value\> correspond to the get command parameters and their valid ranges/states (on/off or numeric). Note: Manual adjustments (e.g., red\_gain) often require the corresponding auto mode (auto\_white\_balance) to be off. backlight\_compensation and wide\_dynamic\_range are often mutually exclusive.  
   * **Example:**  
     \> camera ccu set detail 10  
     OK  
     \>

     \> camera ccu set auto\_white\_balance off  
     OK  
     \> camera ccu set red\_gain 210  
     OK  
     \>

   * **Responses:**  
     * OK  
     * Error message if value is invalid or mode conflict exists.  
10. **camera ccu scene**  
    * **Description:** Recalls a factory or custom CCU scene, or stores the current settings into a custom scene slot.  
    * **Syntax:** camera ccu scene {recall {factory \<1-6\> | custom \<1-3\>} | store custom \<1-3\>}  
    * **Parameters:**  
      * recall factory \<1-6\>: Apply factory scene 1-6 (e.g., Incandescent High, Fluorescent Low).  
      * recall custom \<1-3\>: Apply custom scene A, B, or C.  
      * store custom \<1-3\>: Save current CCU settings to custom scene A, B, or C.  
    * **Examples:**  
      \> camera ccu scene recall factory 3  
      OK  
      \>

      \> camera ccu scene store custom 1  
      OK  
      \>

    * **Responses:**  
      * OK  
11. **camera led**  
    * **Description:** Controls the front status LED.  
    * **Syntax:** camera led {get | on | off}  
    * **Parameters:**  
      * get: Returns current state (led: on or led: off).  
      * on: Turns the LED on (normal operation).  
      * off: Turns the LED off.  
    * **Example:**  
      \> camera led off  
      OK  
      \>

      \> camera led get  
      led: off  
      OK  
      \>

    * **Responses:**  
      * OK  
      * led: {on|off} (for get)  
12. **camera standby**  
    * **Description:** Controls the camera's power state (active or low-power standby).  
    * **Syntax:** camera standby {get | on | off | toggle}  
    * **Parameters:**  
      * get: Returns current state (standby: on or standby: off).  
      * on: Puts the camera into standby mode (stops video).  
      * off: Wakes the camera from standby mode.  
      * toggle: Switches between on and off states.  
    * **Example:**  
      \> camera standby on  
      OK  
      \>

      \> camera standby get  
      standby: on  
      OK  
      \>

    * **Responses:**  
      * OK  
      * standby: {on|off} (for get)  
13. **camera recalibrate**  
    * **Description:** Recalibrates the pan and tilt motors. Use if motors seem misaligned or after a physical jolt.  
    * **Compatibility:** Available on RoboSHOT IW, ConferenceSHOT 10, PrimeSHOT 10/20 HDMI, RoboSHOT 12E/30E NDI, and EasyIP 10/20 models.  
    * **Syntax:** camera recalibrate  
    * **Parameters:** None  
    * **Example:**  
      \> camera recalibrate  
      OK  
      \>

    * **Responses:**  
      * OK  
14. **video mute**  
    * **Description:** Stops/starts sending video output (sends blue/black screen when muted). Does not affect audio.  
    * **Compatibility:** Available on ConferenceSHOT 10, RoboSHOT 20/40 UHD, PrimeSHOT 10/20 HDMI, RoboSHOT 12E/30E NDI, EasyIP 10/20, and RoboFLIP 4K models.  
    * **Syntax:** video mute {get | on | off | toggle}  
    * **Parameters:**  
      * get: Returns current state (mute: on or mute: off).  
      * on: Mutes video output.  
      * off: Unmutes video output.  
      * toggle: Switches between on and off states.  
    * **Example:**  
      \> video mute on  
      OK  
      \>

      \> video mute get  
      mute: on  
      OK  
      \>

    * **Responses:**  
      * OK  
      * mute: {on|off} (for get)  
15. **camera resolution** (RoboSHOT IW only)  
    * **Description:** Gets or sets the camera's primary video output resolution (HDMI/HDBT).  
    * **Compatibility:** This command is listed *only* in the RoboSHOT IW manual. Other models use a physical rotary switch or web UI setting.  
    * **Syntax:** camera resolution {get | set \<resolution\>}  
    * **Parameters:**  
      * get: Returns the current resolution (e.g., "1080p/59.94").  
      * set \<resolution\>: Sets the resolution. Valid values include 1080p/60, 1080p/59.94, 1080p/50, 1080p/30, 1080p/25, 1080i/60, 1080i/59.94, 1080i/50, 720p/60, 720p/59.94, 720p/50.  
    * **Example:**  
      \> camera resolution set 720p/60  
      OK  
      \>

      \> camera resolution get  
      "720p/60"  
      OK  
      \>

    * **Responses:**  
      * OK  
      * "\<resolution\>" (for get)  
16. **camera glass mode** (RoboSHOT IW with Smart Glass only)  
    * **Description:** Controls whether the smart glass opacity is automatic (frosted in standby) or manually controlled.  
    * **Syntax:** camera glass mode {get | set {auto | manual} | toggle}  
    * **Parameters:**  
      * get: Returns current mode (auto or manual).  
      * set auto: Glass is clear when active, frosted in standby.  
      * set manual: Glass state can be controlled via camera glass state command.  
      * toggle: Switches between auto and manual.  
    * **Example:**  
      \> camera glass mode set manual  
      OK  
      \>

    * **Responses:**  
      * OK  
      * {auto|manual} (for get)  
17. **camera glass state** (RoboSHOT IW with Smart Glass only)  
    * **Description:** Manually controls the smart glass opacity (Requires camera glass mode to be manual).  
    * **Syntax:** camera glass state {get | set {clear | frosted} | toggle}  
    * **Parameters:**  
      * get: Returns current state (clear or frosted).  
      * set clear: Makes the glass transparent.  
      * set frosted: Makes the glass opaque.  
      * toggle: Switches between clear and frosted.  
    * **Example:**  
      \> camera glass state set frosted  
      OK  
      \>

    * **Responses:**  
      * OK  
      * {clear|frosted} (for get)  
18. **streaming ip enable**  
    * **Description:** Set or change the state of IP streaming.  
    * **Compatibility:** Available on models with IP streaming (e.g., RoboSHOT 4K HDBT, PrimeSHOT, NDI, EasyIP, RoboSHOT 20/40 UHD).  
    * **Syntax:** streaming ip enable {get | on | off | toggle}  
    * **Parameters:**  
      * get: Returns current state (enabled: true or enabled: false).  
      * on: Enables IP streaming.  
      * off: Disables IP streaming.  
      * toggle: Toggles IP streaming state.  
    * **Example:**  
      \> streaming ip enable on  
      OK  
      \>

    * **Responses:**  
      * OK  
      * enabled: {true|false} (for get)  
19. **streaming settings get**  
    * **Description:** Retrieves current IP streaming configuration details.  
    * **Compatibility:** Available on models with IP streaming.  
    * **Syntax:** streaming settings get  
    * **Parameters:** None  
    * **Example Output (varies by camera/config):**  
      \> streaming settings get  
      IP Custom Frame Rate: 30  
      IP Custom Resolution: 1080p  
      IP Enabled: true  
      IP MTU: 1400  
      IP Port: 554  
      IP Preset Quality: High Quality (Best)  
      IP Preset Resolution: 720p  
      IP Protocol: RTSP  
      IP URL: vaddio-roboshot-hdbt-stream  
      IP Video Mode: preset  
      OK  
      \>

    * **Responses:**  
      * List of streaming parameters and their values.  
      * OK  
20. **network settings get**  
    * **Description:** Retrieves current network interface settings.  
    * **Syntax:** network settings get  
    * **Parameters:** None  
    * **Example Output (varies by camera/config):**  
      \> network settings get  
      Name: eth0:WAN  
      MAC Address: 00:1E:C0:XX:XX:XX  
      IP Address: 192.168.1.100  
      Netmask: 255.255.255.0  
      VLAN: Disabled  
      Gateway: 192.168.1.1  
      OK  
      \>

    * **Responses:**  
      * List of network parameters and their values.  
      * OK  
21. **network ping**  
    * **Description:** Sends ICMP echo requests (pings) to a network host.  
    * **Syntax:** network ping \[count \<count\>\] \[size \<size\>\] \<destination-ip | hostname\>  
    * **Parameters:**  
      * count \<count\> (Optional): Number of pings to send (Default: 5).  
      * size \<size\> (Optional): Size of ping packet in bytes (Default: 56).  
      * \<destination-ip | hostname\>: IP address or hostname to ping.  
    * **Example:**  
      \> network ping 192.168.1.1  
      PING 192.168.1.1 (192.168.1.1): 56 data bytes  
      64 bytes from 192.168.1.1: seq=0 ttl=64 time=1.234 ms  
      ...  
      \--- 192.168.1.1 ping statistics \---  
      5 packets transmitted, 5 packets received, 0% packet loss  
      round-trip min/avg/max \= 1.100/1.200/1.300 ms  
      OK  
      \>

    * **Responses:**  
      * Standard ping output.  
      * OK  
22. **system reboot**  
    * **Description:** Reboots the camera.  
    * **Syntax:** system reboot \[\<seconds\>\]  
    * **Parameters:**  
      * \<seconds\> (Optional): Delay in seconds before rebooting. If omitted, reboots immediately.  
    * **Example:**  
      \> system reboot 10  
      OK  
      \>  
      \[System message indicating reboot in 10 seconds\]

    * **Responses:**  
      * OK (followed by system messages and disconnection)  
23. **system factory-reset**  
    * **Description:** Prepares the camera to reset to factory defaults upon the *next* reboot. Does not reboot immediately.  
    * **Syntax:** system factory-reset {get | on | off}  
    * **Parameters:**  
      * get: Shows if factory reset is scheduled (on) or not (off), considering both software command and hardware switch (if applicable).  
      * on: Schedules a factory reset for the next reboot.  
      * off: Cancels a scheduled factory reset.  
    * **Example:**  
      \> system factory-reset on  
      factory-reset (software): on  
      factory-reset (hardware): off  
      OK  
      \> system reboot  
      OK  
      \>  
      \[Camera reboots and resets to defaults\]

    * **Responses:**  
      * OK  
      * factory-reset (software): {on|off}  
      * factory-reset (hardware): {on|off} (Reports status based on physical switches if present)  
24. **version**  
    * **Description:** Displays firmware and component version information.  
    * **Syntax:** version  
    * **Parameters:** None  
    * **Example Output (varies significantly by model/version):**  
      \> version  
      Commit: d40be67d5b512f18cc8c580be88ee5e18bc31118  
      HDLink: TX4.6.1\*0.04-RX4.6.1\*0.01  
      Pan Motor Version: 0.2.4772  
      Sensor Version: 01.01  
      System Version: RoboSHOT HDBT 3.0.1  
      Tilt Motor Version: 0.2.4772  
      OK  
      \>

    * **Responses:**  
      * List of version information.  
      * OK  
25. **history**  
    * **Description:** Shows previously entered commands in the current Telnet session. Supports recall features (\!\!, \!n, \!-n).  
    * **Syntax:** history \[\<limit\>\]  
    * **Parameters:**  
      * \<limit\> (Optional): Maximum number of commands to display or remember.  
    * **Example:**  
      \> history 5  
      OK  
      \> camera pan left  
      OK  
      \> camera tilt up  
      OK  
      \> history  
      1: history 5  
      2: camera pan left  
      3: camera tilt up  
      4: history  
      OK  
      \> \!\!  
      history  
      \[output repeats\]  
      OK  
      \> \!2  
      camera pan left  
      OK  
      \>

    * **Responses:**  
      * OK  
      * Numbered list of previous commands.  
26. **help**  
    * **Description:** Displays general help text for the Telnet interface, including context-sensitive help (?) and auto-completion (Tab key).  
    * **Syntax:** help  
    * **Parameters:** None  
    * **Example:**  
      \> help  
      \[General help text displayed\]  
      OK  
      \>

    * **Responses:**  
      * Help text.  
      * OK  
27. **exit**  
    * **Description:** Logs out and closes the Telnet connection.  
    * **Syntax:** exit  
    * **Parameters:** None  
    * **Example:**  
      \> exit  
      \[Connection closes\]

    * **Responses:** None (Connection terminates).

## **Serial / RS-232 Commands (VISCA-like)**

**General Notes:**

* Requires connection via RS-232 port (often on a paired OneLINK device or via USB adapter for some models).  
* Baud Rate: 9600 bps or 38400 bps (configurable via DIP switch or web UI depending on model). Settings: 8 data bits, 1 stop bit, No parity, No flow control.  
* Protocol is based on Sony VISCA, but with Vaddio-specific additions/modifications.  
* Packet Structure: Commands start with 8x (where x is the camera address, usually 1), followed by command bytes, and end with FF. Responses start with y0 (where y is 9), followed by response bytes, and end with FF.  
* Error Responses: Specific VISCA error packets (e.g., y0 60 02 FF for Syntax Error).

**(Commands below use camera address x=1 and response prefix y=9)**

### **Commands**

**Movement, Zoom, Focus:**

1. **CAM\_Zoom** (Control Zoom)  
   * **Stop:** 81 01 04 07 00 FF  
   * **Tele (Standard Speed):** 81 01 04 07 02 FF  
   * **Wide (Standard Speed):** 81 01 04 07 03 FF  
   * **Tele (Variable Speed):** 81 01 04 07 2p FF (p \= speed 0-7)  
   * **Wide (Variable Speed):** 81 01 04 07 3p FF (p \= speed 0-7)  
   * **Direct:** 81 01 04 47 0p 0q 0r 0s FF  
     * **pqrs Zoom Position:**  
       * **10x/12x Models:** 0h-4000h  
         * (RoboSHOT 12, 12E \- all variants; ConferenceSHOT 10; RoboSHOT IW; PrimeSHOT 10; EasyIP 10; RoboFLIP 4K)  
       * **20x/30x Models:** 0h-7AC0h  
         * (RoboSHOT 30, 30E \- all variants; RoboSHOT 20 UHD; RoboSHOT 40 UHD; PrimeSHOT 20; EasyIP 20\)  
   * **Response (Ack):** 90 41 FF (Acknowledge)  
   * **Response (Complete):** 90 51 FF (Completion)  
2. **CAM\_Focus** (Control Focus)  
   * **Stop:** 81 01 04 08 00 FF  
   * **Far (Standard Speed):** 81 01 04 08 02 FF  
   * **Near (Standard Speed):** 81 01 04 08 03 FF  
   * **Far (Variable Speed):** 81 01 04 08 2p FF (p \= speed 0-7)  
   * **Near (Variable Speed):** 81 01 04 08 3p FF (p \= speed 0-7)  
   * **Direct:** 81 01 04 48 0p 0q 0r 0s FF (pqrs \= focus position, e.g., 1000h-F000h)  
   * **Auto Focus:** 81 01 04 38 02 FF  
   * **Manual Focus:** 81 01 04 38 03 FF  
   * **Toggle Auto/Manual:** 81 01 04 08 10 FF  
   * **One Push Trigger:** 81 01 04 18 01 FF  
   * **Response (Ack):** 90 41 FF  
   * **Response (Complete):** 90 51 FF  
3. **Pan-TiltDrive** (Control Pan/Tilt)  
   * **Up:** 81 01 06 01 vv ww 03 01 FF (vv=Pan Speed 01h-18h, ww=Tilt Speed 01h-14h)  
   * **Down:** 81 01 06 01 vv ww 03 02 FF  
   * **Left:** 81 01 06 01 vv ww 01 03 FF  
   * **Right:** 81 01 06 01 vv ww 02 03 FF  
   * **UpLeft:** 81 01 06 01 vv ww 01 01 FF  
   * **UpRight:** 81 01 06 01 vv ww 02 01 FF  
   * **DownLeft:** 81 01 06 01 vv ww 01 02 FF  
   * **DownRight:** 81 01 06 01 vv ww 02 02 FF  
   * **Stop:** 81 01 06 01 vv ww 03 03 FF  
   * **Home:** 81 01 06 04 FF  
   * **Absolute Position:** 81 01 06 02 vv ww 0Y 0Y 0Y 0Y 0Z 0Z 0Z 0Z FF  
     * **YYYY (Pan) / ZZZZ (Tilt) Position Ranges:**  
       * **RoboSHOT 20/40 UHD:** Pan(1008h-EFF0h), Tilt(12C0h-DFE0h)  
       * **All other RoboSHOT, PrimeSHOT, EasyIP, RoboFLIP, ConferenceSHOT models:** Pan(90E2h-6BD8h), Tilt(EB99h-3D59h)  
       * **RoboSHOT IW:** Manual states "Pan(????h-????h), Tilt(????h-????h)". Use other RoboSHOT values as likely default.  
   * **Response (Ack):** 90 41 FF  
   * **Response (Complete):** 90 51 FF  
4. **CAM\_Memory** (Preset Control)  
   * **Reset (Clear):** 81 01 04 3F 00 0p FF (p=Preset\# 0h-Fh for 1-16)  
   * **Set (Store):** 81 01 04 3F 01 0p FF  
   * **Set (Store w/ Scene):** 81 01 04 3F 21 0p FF  
   * **Recall:** 81 01 04 3F 02 0p FF  
   * **Set Tri-Sync:** 81 01 04 3F 11 0p 0q 0r FF (qr=Speed 01h-18h)  
     * **Note:** This command is **NOT** supported on **ConferenceSHOT 10** and **PrimeSHOT 10/20 HDMI** models.  
   * **Set Tri-Sync w/ Scene:** 81 01 04 3F 31 0p 0q 0r FF  
     * **Note:** This command is **NOT** supported on **ConferenceSHOT 10** and **PrimeSHOT 10/20 HDMI** models.  
   * **Response (Ack):** 90 41 FF  
   * **Response (Complete):** 90 51 FF

**Inquiry Commands (Movement/Zoom/Focus):**

1. **Pan-TiltPosInq** (Inquire Pan/Tilt Position)  
   * **Command:** 81 09 06 12 FF  
   * **Response:** 90 50 0w 0w 0w 0w 0z 0z 0z 0z FF (wwww=Pan Pos, zzzz=Tilt Pos)  
2. **CAM\_ZoomPosInq** (Inquire Zoom Position)  
   * **Command:** 81 09 04 47 FF  
   * **Response:** 90 50 0p 0q 0r 0s FF (pqrs=Zoom Pos)  
3. **CAM\_FocusPosInq** (Inquire Focus Position)  
   * **Command:** 81 09 04 48 FF  
   * **Response:** 90 50 0p 0q 0r 0s FF (pqrs=Focus Pos)  
4. **CAM\_FocusModeInq** (Inquire Focus Mode)  
   * **Command:** 81 09 04 38 FF  
   * **Response (Auto):** 90 50 02 FF  
   * **Response (Manual):** 90 50 03 FF

**Color and Light Management Commands:**  
*(Many commands follow a Reset/Up/Down/Direct pattern)*

1. **CAM\_WB** (White Balance Mode)  
   * **Auto:** 81 01 04 35 00 FF  
   * **Manual:** 81 01 04 35 05 FF  
2. **CAM\_RGain** (Red Gain \- Manual WB Only)  
   * **Reset:** 81 01 04 03 00 FF  
   * **Up:** 81 01 04 03 02 FF  
   * **Down:** 81 01 04 03 03 FF  
   * **Direct:** 81 01 04 43 00 00 0p 0q FF  
     * **pq Range:** 00h-FFh (Most Models) or 00h-14h (PrimeSHOT models)  
3. **CAM\_BGain** (Blue Gain \- Manual WB Only)  
   * **Reset:** 81 01 04 04 00 FF  
   * **Up:** 81 01 04 04 02 FF  
   * **Down:** 81 01 04 04 03 FF  
   * **Direct:** 81 01 04 44 00 00 0p 0q FF  
     * **pq Range:** 00h-FFh (Most Models) or 00h-14h (PrimeSHOT models)  
4. **CAM\_AE** (Auto Exposure Mode)  
   * **Auto (Full Auto/Auto Iris):** 81 01 04 39 00 FF  
   * **Manual:** 81 01 04 39 03 FF  
5. **CAM\_Shutter** (Shutter Speed \- Manual AE or Shutter Priority)  
   * **Reset:** 81 01 04 0A 00 FF  
   * **Up:** 81 01 04 0A 02 FF  
   * **Down:** 81 01 04 0A 03 FF  
   * **Direct:** 81 01 04 4A 00 00 0p 0q FF (pq \= Position 00h-15h)  
   * pq Value to Shutter Speed Mapping (All Models):  
     | Value | 60/59.94/30/29.97 fps | 50/25 fps |  
     | :--- | :--- | :--- |  
     | 0x15 | 1/10000 | 1/10000 |  
     | 0x14 | 1/6000 | 1/6000 |  
     | 0x13 | 1/4000 | 1/3500 |  
     | 0x12 | 1/3000 | 1/2500 |  
     | 0x11 | 1/2000 | 1/1750 |  
     | 0x10 | 1/1500 | 1/1250 |  
     | 0x0F | 1/1000 | 1/1000 |  
     | 0x0E | 1/725 | 1/600 |  
     | 0x0D | 1/500 | 1/425 |  
     | 0x0C | 1/350 | 1/300 |  
     | 0x0B | 1/250 | 1/215 |  
     | 0x0A | 1/180 | 1/150 |  
     | 0x09 | 1/125 | 1/120 |  
     | 0x08 | 1/100 | 1/100 |  
     | 0x07 | 1/90 | 1/75 |  
     | 0x06 | 1/60 | 1/50 |  
     | 0x05 | 1/30 | 1/25 |  
     | 0x04 | 1/15 | 1/12 |  
     | 0x03 | 1/8 | 1/6 |  
     | 0x02 | 1/4 | 1/3 |  
     | 0x01 | 1/2 | 1/2 |  
     | 0x00 | 1/1 | 1/1 |  
6. **CAM\_Iris** (Iris Setting \- Manual AE or Iris Priority)  
   * **Reset:** 81 01 04 0B 00 FF  
   * **Up:** 81 01 04 0B 02 FF  
   * **Down:** 81 01 04 0B 03 FF  
   * **Direct:** 81 01 04 4B 00 00 0p 0q FF (pq \= Position)  
   * **pq Value to F-Stop Mapping (Group 1 \- Most Models):**  
     * (RoboSHOT 12/30 HDBT, 12/30 CAT-5, 12/30 HDMI, 12/30 SDI, 12 USB, IW, NDI, EasyIP, RoboFLIP, ConferenceSHOT 10\)  
       | Value | Iris |  
       | :--- | :--- |  
       | 0x11 | F1.6 |  
       | 0x10 | F2 |  
       | 0x0F | F2.4 |  
       | 0x0E | F2.8 |  
       | 0x0D | F3.4 |  
       | 0x0C | F4 |  
       | 0x0B | F4.8 |  
       | 0x0A | F5.6 |  
       | 0x09 | F6.8 |  
       | 0x08 | F8 |  
       | 0x07 | F9.6 |  
       | 0x06 | F11 |  
       | 0x05 | F14 |  
       | 0x00 | CLOSED |  
   * pq Value to F-Stop Mapping (Group 2 \- RoboSHOT 20 UHD):  
     | Value | Iris |  
     | :--- | :--- |  
     | 0x11 | F1.8 |  
     | 0x10 | F2 |  
     | 0x0F | F2.4 |  
     | 0x0E | F2.8 |  
     | 0x0D | F3.4 |  
     | 0x0C | F4 |  
     | 0x0B | F4.8 |  
     | 0x0A | F5.6 |  
     | 0x09 | F6.8 |  
     | 0x08 | F8 |  
     | 0x07 | F9.6 |  
     | 0x06 | F11 |  
     | 0x05 | F14 |  
     | 0x00 | CLOSE |  
   * pq Value to F-Stop Mapping (Group 3 \- PrimeSHOT 10/20 HDMI):  
     | Value | Iris |  
     | :--- | :--- |  
     | 0x11 | F1.6 |  
     | 0x10 | F2.0 |  
     | 0x0F | F2.4 |  
     | 0x0E | F2.8 |  
     | 0x0D | F3.4 |  
     | 0x0C | F4.0 |  
     | 0x0B | F4.8 |  
     | 0x0A | F5.6 |  
     | 0x09 | F6.8 |  
     | 0x08 | F8.0 |  
     | 0x07 | F9.6 |  
     | 0x06 | F11 |  
     | 0x00 | CLOSED |  
7. **CAM\_Gain** (Gain Setting \- Manual AE Only)  
   * **Reset:** 81 01 04 0C 00 FF  
   * **Up:** 81 01 04 0C 02 FF  
   * **Down:** 81 01 04 0C 03 FF  
   * **Direct:** 81 01 04 4C 00 00 0p 0q FF (pq \= Position)  
   * **pq Value to Gain dB Mapping (Group 1 \- Most Models):**  
     * (RoboSHOT 12/30 HDBT, 12/30 CAT-5, 12/30 HDMI, 12/30 SDI, 12 USB, IW, NDI, EasyIP, RoboFLIP, ConferenceSHOT 10, PrimeSHOT 10/20)  
       | Value | Steps | Gain (dB) |  
       | :--- | :--- | :--- |  
       | 0x0F | 28 | 77.8 |  
       | 0x0E | 26 | 44.4 |  
       | 0x0D | 24 | 41.0 |  
       | 0x0C | 22 | 37.5 |  
       | 0x0B | 20 | 34.1 |  
       | 0x0A | 18 | 30.7 |  
       | 0x09 | 16 | 27.3 |  
       | 0x08 | 14 | 23.9 |  
       | 0x07 | 12 | 20.5 |  
       | 0x06 | 10 | 17.1 |  
       | 0x05 | 8 | 13.7 |  
       | 0x04 | 6 | 10.2 |  
       | 0x03 | 4 | 6.8 |  
       | 0x02 | 2 | 3.4 |  
       | 0x01 | 0 | 0 |  
   * pq Value to Gain dB Mapping (Group 2 \- RoboSHOT 20/40 UHD):  
     | Value | Gain (dB) |  
     | :--- | :--- |  
     | 0x10 | 45 dB |  
     | 0x0F | 42 dB |  
     | 0x0E | 39 dB |  
     | 0x0D | 36 dB |  
     | 0x0C | 33 dB |  
     | 0x0B | 30 dB |  
     | 0x0A | 27 dB |  
     | 0x09 | 24 dB |  
     | 0x08 | 21 dB |  
     | 0x07 | 18 dB |  
     | 0x06 | 15 dB |  
     | 0x05 | 12 dB |  
     | 0x04 | 9 dB |  
     | 0x03 | 6 dB |  
     | 0x02 | 3 dB |  
     | 0x01 | 0 dB |  
8. **CAM\_BackLight** (Backlight Compensation)  
   * **On:** 81 01 04 33 02 FF  
   * **Off:** 81 01 04 33 03 FF  
9. **CAM\_WD** (Wide Dynamic Range)  
   * **On:** 81 01 04 3D 02 FF  
   * **Off:** 81 01 04 3D 03 FF  
10. **CAM\_Aperture** (Detail/Sharpness)  
    * **Reset:** 81 01 04 02 00 FF  
    * **Up:** 81 01 04 02 02 FF  
    * **Down:** 81 01 04 02 03 FF  
    * **Direct:** 81 01 04 42 00 00 0p 0q FF (pq \= 0h-Fh or 0h-Ah)

**Inquiry Commands (Color/Light):**

1. **CAM\_WBModeInq**  
   * **Command:** 81 09 04 35 FF  
   * **Response (Auto):** 90 50 00 FF  
   * **Response (Manual):** 90 50 05 FF  
2. **CAM\_RGainInq**  
   * **Command:** 81 09 04 43 FF  
   * **Response:** 90 50 00 00 0p 0q FF (pq=Red Gain)  
3. **CAM\_BGainInq**  
   * **Command:** 81 09 04 44 FF  
   * **Response:** 90 50 00 00 0p 0q FF (pq=Blue Gain)  
4. **CAM\_AEModeInq**  
   * **Command:** 81 09 04 39 FF  
   * **Response (Auto):** 90 50 00 FF  
   * **Response (Manual):** 90 50 03 FF  
5. **CAM\_ShutterPosInq**  
   * **Command:** 81 09 04 4A FF  
   * **Response:** 90 50 00 00 0p 0q FF (pq=Shutter Pos)  
6. **CAM\_IrisPosInq**  
   * **Command:** 81 09 04 4B FF  
   * **Response:** 90 50 00 00 0p 0q FF (pq=Iris Pos)  
7. **CAM\_GainPosInq**  
   * **Command:** 81 09 04 4C FF  
   * **Response:** 90 50 00 00 0p 0q FF (pq=Gain Pos)  
8. **CAM\_WDModeInq**  
   * **Command:** 81 09 04 3D FF  
   * **Response (On):** 90 50 02 FF  
   * **Response (Off):** 90 50 03 FF  
9. **CAM\_BackLightModeInq**  
   * **Command:** 81 09 04 33 FF  
   * **Response (On):** 90 50 02 FF  
   * **Response (Off):** 90 50 03 FF  
10. **CAM\_ApertureInq**  
    * **Command:** 81 09 04 42 FF  
    * **Response:** 90 50 00 00 0p 0q FF (pq=Aperture Gain)

**Other Commands:**

1. **CAM\_Power** (Standby Control)  
   * **On (Wake):** 81 01 04 00 02 FF  
   * **Off (Standby):** 81 01 04 00 03 FF  
2. **CAM\_Mute** (Video Mute)  
   * **On:** 81 01 04 75 02 FF  
   * **Off:** 81 01 04 75 03 FF  
   * **Toggle:** 81 01 04 75 10 FF  
3. **Smart\_Glass\_Mode** (RoboSHOT IW Smart Glass Only)  
   * **Auto:** 81 01 08 0B 02 FF  
   * **Manual:** 81 01 08 0B 03 FF  
4. **Smart\_Glass\_Assign** (RoboSHOT IW Smart Glass Only \- Manual Mode)  
   * **Clear:** 81 01 08 0A 02 FF  
   * **Frosted:** 81 01 08 0A 03 FF

**Other Inquiry Commands:**

1. **CAM\_PowerInq** (Inquire Standby Status)  
   * **Command:** 81 09 04 00 FF  
   * **Response (On):** 90 50 02 FF  
   * **Response (Off/Standby):** 90 50 03 FF  
2. **CAM\_MuteModeInq** (Inquire Video Mute Status)  
   * **Command:** 81 09 04 75 FF  
   * **Response (On):** 90 50 02 FF  
   * **Response (Off):** 90 50 03 FF  
3. **Vaddio\_ModelInq** (Inquire Camera Model \- Response varies by model)  
   * **Command:** 81 09 08 0e FF  
   * **Responses (from all provided manuals):**  
     * 90 50 05 00 00 00 00 FF \- RoboSHOT 12 (CAT-5)  
     * 90 50 05 01 00 00 00 FF \- RoboSHOT 30 (CAT-5)  
     * 90 50 05 02 00 00 00 FF \- RoboSHOT 12 USB  
     * 90 50 05 04 00 00 00 FF \- RoboSHOT 12 HDMI  
     * 90 50 05 05 00 00 00 FF \- RoboSHOT 30 HDMI  
     * 90 50 05 06 00 00 00 FF \- RoboSHOT 12 HD-SDI  
     * 90 50 05 07 00 00 00 FF \- RoboSHOT 30 HD-SDI  
     * 90 50 05 08 00 00 00 FF \- ConferenceSHOT 10  
     * 90 50 05 0A 00 00 00 FF \- RoboSHOT 12 HDBT  
     * 90 50 05 0B 00 00 00 FF \- RoboSHOT 30 HDBT  
     * 90 50 05 0C 00 00 00 FF \- RoboSHOT 12E NDI  
     * 90 50 05 0D 00 00 00 FF \- RoboSHOT 30E NDI  
     * 90 50 05 0E 00 00 00 FF \- EasyIP 10 Camera  
     * 90 50 05 0F 00 00 00 FF \- EasyIP 20 Camera  
     * 90 50 05 10 00 00 00 FF \- RoboSHOT IW  
     * 90 50 04 60 00 00 00 FF \- PrimeSHOT 10 HDMI  
     * 90 50 04 68 00 00 00 FF \- PrimeSHOT 20 HDMI  
     * 90 50 06 01 00 00 00 FF \- RoboSHOT 20 UHD  
     * 90 50 06 04 00 00 00 FF \- RoboFLIP 4K  
     * 90 50 08 00 00 00 00 FF \- RoboSHOT 12E CAT-5 (Inferred)  
     * 90 50 08 01 00 00 00 FF \- RoboSHOT 30E CAT-5 (Inferred)  
     * 90 50 08 02 00 00 00 FF \- RoboSHOT 12E USB (Inferred)  
     * 90 50 08 03 00 00 00 FF \- RoboSHOT 30E USB (Inferred)  
     * 90 50 08 04 00 00 00 FF \- RoboSHOT 12E HDMI (Inferred)  
     * 90 50 08 05 00 00 00 FF \- RoboSHOT 30E HDMI (Inferred)  
* **90 50 08 06 00 00 00 FF \- RoboSHOT 12E SDI (Confirmed)**  
* 90 50 08 07 00 00 00 FF \- RoboSHOT 30E SDI (Confirmed)  
  \* 90 50 08 0A 00 00 00 FF \- RoboSHOT 12E HDBT (Inferred)  
  \* 90 50 08 0B 00 00 00 FF \- RoboSHOT 30E HDBT (Inferred)  
  * **Note:** Model inquiry codes for the following cameras were not found in the provided manuals and are missing from this list:  
    * RoboSHOT 4K 12E/30E (HDBT)  
    * RoboSHOT 40 UHD  
4. **Smart\_Glass\_ModeInq** (RoboSHOT IW Smart Glass Only)  
   * **Command:** 81 09 08 0B FF  
   * **Response (Auto):** 90 50 02 FF  
   * **Response (Manual):** 90 50 03 FF  
5. **Smart\_Glass\_AssignInq** (RoboSHOT IW Smart Glass Only)  
   * **Command:** 81 09 08 0A FF  
   * **Response (Clear):** 90 50 02 FF  
   * **Response (Frosted):** 90 50 03 FF

*End of Document*