_User Guide for Ostinato_

# Quickstart #

_NOTE_: You need admin privileges to run Ostinato

  1. At startup note that the main workspace is divided into 3 main sections - the ports list, streams list and statistics window - <br>
![](images/mainWinSections.png)
  1. You should see a port group entry for "127.0.0.1" in the ports list with a "green" (connected) status
  1. Expand the port group and you should see all the ports on your local system (if you don't see any ports, check [FAQ - Port group has no interfaces](/pstavirs/ostinato/wiki/FAQ#q-i-dont-see-any-ports-in-my-port-list--q-im-unable-to-expand-the-port-group--q-port-group-has-no-interfaces))
  1. Select a port in the ports list
  1. In the Stream List pane, right click and create a new stream
  1. Select the newly created stream and right click to edit it (or alternatively double-click on the stream icon to edit)
  1. In the just opened Stream Configuration Dialog, select the protocols, fill in the protocol fields, configure no of packets, burst parameters and rates. Click OK after you finish.
  1. Click the "Apply" Button in the Stream List pane **(IMPORTANT)**
  1. In the Statistics window, select the same port (select the whole column by clicking on the port heading) for which you configured the stream **(IMPORTANT)**
  1. Click the "Start Transmit" button

Click on the below screenshot to watch a video showing the above steps -
[![Ostinato Screencast](http://img.youtube.com/vi/On64lQYEFlY/0.jpg)](https://www.youtube.com/watch?v=On64lQYEFlY)

# Agent-Controller Architecture #
Ostinato has a agent-controller architecture. There are two corresponding binaries - `ostinato` is the GUI agent and `drone` is the controller. The agent can also be a python script using the `python-ostinato` bindings module. The agent runs on a computer and connects to one or more computers running the controller (drone). The agent can then access and control all ports of all connected controllers. The controller can be connected to and thus shared by multiple agents at a time. The agent and controllers can run on different Operating Systems - e.g. you can have a Ostinato GUI agent running on Windows connected to both a Windows Server and a Linux Server running the controller.

**Ports you see/control via the agent (GUI/Python) are the ports on the controller - the controller does all the traffic generation/capture etc.**

> Ostinato agent-controller architecture is **NOT** like the iperf client-server architecture

The agent and controller can also run on the same computer - **this is the default mode**. A local controller is represented by the loopback IP address 127.0.0.1

**IMPORTANT**: The GUI agent sends stream configuration information to the controller only when you click the "Apply" button. So if you add/delete/edit streams but forget to click "Apply", your changes won't be reflected when you start the transmit

# Ports List #
![](images/portsList.png)

The ports list shows all the ports that you can control. Ports are grouped into Port Groups. A Port Group is just a computer or device (local or remote) running the controller component (drone).

The port group status icons are as follows -

| Icon | Description |
|:----:|:------------|
| ![Red](https://github.com/pstavirs/ostinato/blob/master/client/icons/bullet_red.png) | The client is not connected to the port group |
| ![Orange](https://github.com/pstavirs/ostinato/blob/master/client/icons/bullet_orange.png) | The agent is trying to connect to the port group |
| ![Green](https://github.com/pstavirs/ostinato/blob/master/client/icons/bullet_green.png) | The agent is connected to the port group     |
| ![!](https://github.com/pstavirs/ostinato/blob/master/client/icons/bullet_error.png) | The agent faced some error connecting to the port group |

The port status icons are as follows -

| Icon | Description |
|:----:|:------------|
| ![White](https://github.com/pstavirs/ostinato/blob/master/client/icons/bullet_white.png) | The port current link status is unknown |
| ![Red](https://github.com/pstavirs/ostinato/blob/master/client/icons/bullet_red.png)     | The port link status is down            |
| ![Green](https://github.com/pstavirs/ostinato/blob/master/client/icons/bullet_green.png) | The port link status is up              |

NOTE: If port is administratively disabled, it may not be listed - this is a Pcap/WinPcap limitation. If no ports are listed - check that drone (the controller component) is running with administrative privileges. For more troubleshooting tips, check the [FAQ](/pstavirs/ostinato/wiki/FAQ)

## Actions ##
| **Icon** | **Action** | **Description** |
|:---------|:-----------|:----------------|
| ![Add(+)](https://github.com/pstavirs/ostinato/blob/master/client/icons/portgroup_add.png) | New Port Group | Adds a new remote computer to the list and connects to it. You can specify a hostname or IP address and optionally the port number |
| ![Delete(-)](https://github.com/pstavirs/ostinato/blob/master/client/icons/portgroup_delete.png) | Delete Port Group | Deletes a remote computer from the list |
| ![Connect](https://github.com/pstavirs/ostinato/blob/master/client/icons/portgroup_connect.png) | Connect Port Group | Attempts to reconnect to a disconnected remote computer |
| ![Disconnect](https://github.com/pstavirs/ostinato/blob/master/client/icons/portgroup_disconnect.png) | Disconnect Port Group | Disconnects from a remote computer. The remote computer is not removed from the list. You can connect to it again |
| | Exclusive Port Control | See [Exclusive Port Control](#exclusive-port-control)|
| | Port Configuration | Configure [Port properties](#port-configuration) |

## Controlling multiple computers ##
  1. On the remote computer that you want to control, run drone (the controller component)
  1. In the Ostinato GUI, goto File | New Port Group and enter the IP address
  1. The remote computer should appear as a new Port Group in the Ports List

You can connect to any number of remote computers

## Port Configuration ##
Currently the following port properties are available -

### Transmit Mode ###
**Sequential Streams**: Streams are sent one after the other in a sequential fashion. All packets of one stream are sent before the next stream.

_Example_: There are 2 streams - TCP and UDP, the TCP stream configured to send 100 packets at the rate of 10 packets/sec and the UDP stream configured to send 500 packets at the rate of 5 packets/sec. In _sequential streams_ transmit mode, 100 TCP packets will be sent first at the rate of 10 packets/sec, followed by 500 UDP packets at the rate of 5 packets/sec.

**Interleaved Streams**: Streams are interleaved based on their packet/burst rate. Packets of all streams are sent together in an interleaved fashion. This is a "continuous" mode - you cannot configure the number of packets/bursts to be sent, you can only configure the packet/burst rates.

_Example_: There are 2 streams - TCP and UDP, the TCP stream configured to send at the rate of 10 packets/sec and the UDP stream configured to send at the rate of 5 packets/sec. In _interleaved streams_ transmit mode, 15 packets will be sent per second, of which 10 packets will be TCP and 5 will be UDP.

### Reservation ###
Starting version 0.7, you can "reserve" ports that you are using - once reserved, other agents that connect to the same drone controller will see your name against the port. If a port is reserved by someone else, you can "force-reserve" it.

**Note that reserving a port does NOT restrict others from changing any attributes of the port or even the streams configured on the port. Users are still expected to be cooperative and play nice with each other.**

The name used for reservation is taken from the `USER` environment variable (`USERNAME`, for Windows users)

You can restrict the list of ports to your reserved ports using View | Show My Reserved Ports Only

### Exclusive Port Control ###
Exclusive Port Control for Controlled Environment Testing is an "experimental" feature

To prevent the OS from sending packets on a port that you are using, you can take exclusive control of the port. To do so, select the port in the ports list, goto File | Exclusive Control (alternatively, right-click and use the same option from the context menu).

If exclusive control was granted the port's icon in the ports list is decorated with a ringed border as shown below for Port 0 and Port 2 -

![Ringed Border](images/portExcl.png)

NOTE: This feature is currently available only on Windows and not on other platforms. For Windows, this feature is implemented by using an external command line application - [bindconfig](https://github.com/pstavirs/bindconfig)

# Creating, editing, duplicating and deleting streams #
To create a stream, first select the appropriate port in the ports list and then goto File | New Stream (alternatively use the right-click context menu).

To insert a stream between two existing streams, select the bottom stream and then create a new stream - the new stream will be created before the selected stream.

To name the stream, double-click inside the 'name' cell and type a suitable name. The stream can be enabled or disabled using the checkbox. You can configure the flow of packets across all the streams using the 'Goto' column. By default after sending one stream, Ostinato proceeds to the next. You can alternatively configure it to stop or go back to the first stream.

![Stream List](images/streamsList.png)

To configure more details about a stream including protocols, packet lengths, rates etc, see [Stream Configuration](#stream-configuration)

Starting version 0.7, to duplicate one or more streams, select the stream(s) that you wish to duplicate and then goto File | Duplicate Stream (alternatively use the right-click context menu) - you will be prompted to enter the number of copies you wish to create.

To delete a stream, select the stream(s) and then goto File | Delete Stream (alternatively use the right-click context menu)

**IMPORTANT**: The agent sends stream configuration information to the controller only when you click the "Apply" button. So if you add/delete/edit streams but forget to click "Apply", your changes won't be reflected when you start the transmit

# Opening and Saving Stream Files #
To open a stream file, first select the appropriate port in the ports list and then goto File | Open Streams (alternatively use the right-click context menu).

To save the streams configured on a port to a file, first select the appropriate port in the ports list and then goto File | Save Streams (alternatively use the right-click context menu).

Ostinato has its own native [file format](/pstavirs/ostinato/wiki/FileFormat). Starting version 0.4, you can import/export PCAP and PDML files. Starting version 0.7, you can export the configured streams as a python script for use with [python-ostinato](/pstavirs/ostinato/wiki/PythonScripting) - however, you cannot import a python script into the GUI.

# Stream Configuration #
To configure a stream's properties select the stream and goto File | Edit Stream (or alternatively use the right-click context menu). You can even double click the stream icon in the stream list to edit the stream.

Whichever method you employ to edit the stream, you will now see the Stream Configuration Dialog Box. This dialog box has five tabbed pages -

![Stream Config Dialog Top Tab Bar](images/scdTabBar.png)

## Protocol Selection ##
### Frame Length ###
![SCD - Frame Length](images/scdFrameLen.png)

On this page, you can configure the frame length. You can set the frame length to be a fixed value or use any of the other modes viz. incrementing, decrementing or random. For the non-fixed modes, you can configure a minimum and maximum value between which the frame length will vary.

NOTE: For the non-fixed modes, you should configure the stream to send more than 1 packet otherwise you may not see any variation in the frame lengths.

NOTE: The frame length values specified includes the 4 byte FCS.

### Protocols (Simple Mode) ###
![SCD - Protocol Selection (simple)](images/scdProtoSimple.png)

For most usual cases, you can configure the protocols in your packet by clicking on the appropriate radio buttons as desired. Only standard combinations of the various protocols are allowed here (e.g. you can't have have TCP after ARP).

If you need a non standard combination, click on [advanced mode](#protocols-advanced-mode). Other cases when you may need advanced mode are  -
  * More than 2 VLAN tags
  * If you need to use the "UserScript" protocol

NOTE: Each protocol level group here has a "Other" choice - this is not available for user selection but is used when a non-standard combination is selected using the advanced mode

### Protocols (Advanced Mode) ###
![SCD - Protocol Selection (Advanced)](images/scdProtoAdv.png)

In this mode, you can stack the protocols that you need in any order that you want (unlike simple mode no checks are performed and you can stack TCP following ARP). You can also stack multiple protocols of the same type (e.g. IP over IP)

The left pane shows all the available protocols. The right pane shows the protocols that you select for your packet in the order that you want

Use the following toolbar buttons to configure the protocols required and their order -

| Icon | Description |
|:----:|:------------|
| ![Right Arrow](https://github.com/pstavirs/ostinato/blob/master/client/icons/arrow_right.png) | Adds the protocol(s) selected in the left pane to the right pane |
| ![Up Arrow](https://github.com/pstavirs/ostinato/blob/master/client/icons/arrow_up.png) | Moves the protocol selected in the right pane up in order |
| ![Down Arrow](https://github.com/pstavirs/ostinato/blob/master/client/icons/arrow_down.png) | Moves the protocol selected in the right pane down in order |
| ![Delete (-)](https://github.com/pstavirs/ostinato/blob/master/client/icons/delete.png) | Removes the protocol selected in the right pane from the selected list of protocols |

## Protocol Data ##
On this page you can configure the fields for each protocol that you selected in the [Protocol Selection page](#protocol-selection)

![SCD - Protocol Data](images/scdProtoData.png)

Click on the protocol name button to open up the configuration widget for the particular protocol and fill in values as desired.

NOTE: Currently "Protocol Id" fields for the implemented protocols cannot be modified (e.g. if you have Ethernet followed by IP, the Ethertype will be set to 0x0800 - you cannot change it)

## Variable Fields ##
Some protocols allow configuring variable fields on the protocol data page for some fields (e.g. Mac/IP addresses). This page (available starting version 0.7) allows you to vary any field of any protocol, irrespective of whether you can do the same on the protocol data page or not.

![SCD - Variable Fields](images/scdVariableField.png)

Select the protocol, click the `'+'` button to add a variable field, select the variable field in the list and then specify which protocol field to vary and how. You can specify 'custom' fields also, if required.

The computation used for varying fields is as follows -
```
new = (old AND ~mask) OR ((value op n*step) AND mask)
```
where
  * _old_ is 8/16/32-bit value (depending on counter _type_) starting at _offset_ bytes from start of protocol
  * _op_ is based on the mode - _increment/decrement/random_
  * _n_ varies from _0_ to _(count-1)_
  * _new_ is the value that will replace _old_

NOTE: The above computation has an implication for how value/step needs to be provided for fields which aren't aligned to the least significant bit of the counter type - in other words, fields which have trailing zeroes in the mask.

Consider the vlan header format (numbers in braces indicate field size in bits) -
```
+-----------------------+------+-----+-----------+
|         TPID          | Prio | CFI |  VLAN ID  |
|         (16)          |  (3) | (1) |    (12)   |
+-----------------------+------+-----+-----------+
```

Using a Counter8, the 3-bit priority field (possible values 0 to 7) is at byte offset 2 with a mask of 0xE0 - to vary this field between values 3 and 6, you will have to configure (initial) value as 96 (hex 0x60), count as 4 and step as 32 (hex 0x20).

## Stream Control ##
![SCD - Rates](images/scdRates.png)

On this page you can configure whether you send packets or bursts.

If you send packets, you can configure the number of packets to send and the pkts/sec rate at which to send the packets.

If you send bursts, you can configure the number of bursts to send and the bursts/sec rate at which to send the bursts; additionally you can configure the burst size in terms of packets per burst (all packets in a burst are sent back to back without any delay between them)

You can also configure the stream transmission order here. After this stream, you can either goto the next stream in the stream list order, or goto stream 0 (i.e. go back to the first stream in the stream list), or stop transmission (even if there are subsequent streams in the stream list)

**NOTE**: Depending upon the [Transmit Mode](#transmit-mode), some fields may not be available

**IMPORTANT**: Ostinato tries its best to send the stream at the rate you have requested - but cannot guarantee it. The rates and accuracy achievable for a port depends on the computer running the controller component (drone). The computer's inherent processing capability and the current load on the computer are big factors that may affect the rates. See the [FAQ "top-speed"](/pstavirs/ostinato/wiki/FAQ#q-what-is-the-maximum-transmit-rate-that-ostinato-supports) question for achieving maximum transmit rate.

## Packet View ##
![SCD - Packet View](images/scdPktView.png)

On this page you can view the packet that you configured in the traditional fashion - tree view and hex dump.

**Unimplemented**
  * If you have configured multiple packets and a varying packet field, you can only view the first of those packets
  * You can click on any item in the tree view to highlight the corresponding bytes in the hexdump pane, but not vice-versa

# Average/Aggregate Port Rates #
The average/aggregate port rate for all the active streams combined is displayed. Changing the average/aggregate port rate will change the rate for all active streams. The delta of the old rate and new rate is distributed amongst all the active streams such that the ratio of rates between the streams remain the same.

# Device Emulation #
Starting version 0.8, you can emulate multiple devices/hosts with ARP/NDP and ping support. Streams can be configured to resolve their MAC addresses using ARP/NDP if corresponding device(s) are configured.

![Device Mac Resolve](images/deviceMacResolve.png)

Before triggering stream transmit, invoke ARP/NDP resolution using the ![](https://github.com/pstavirs/ostinato/blob/master/client/icons/neighbor_resolve.png) _Resolve Neighbors_ button in the Statistics Window (see [Statistic Window Actions](#actions-1)). The controller will resolve all the Gateway IP addresses and all the destination IP addresses configured in each stream by sending a ARP/NDP request to the DUT. If ARP/NDP is not resolved (or failed), `00:00:00:00:00:00` will be used as the MAC address. You can check if all ARP/NDP are resolved in the [Device Information](#device-information) pane.

In the reverse direction, if the DUT sends ARP/NDP request for any of the emulated device's IP address, the Controller will reply back with a suitable ARP/NDP reply. Similarly, if the DUT sends a ping (IPv4 or IPv6) request, it would reply with a ping reply.

## Device Configuration ##

Instead of configuring each device individually, you configure a device group and specify the number of devices in the group. This makes it easy to configure multiple devices by configuring only a single device group.

To create a device group, first select the appropriate port in the ports list and then goto File | New Device Group (alternatively, click the Devices Tab and use the right-click context menu).

![Device Group List](images/deviceGroupList.png)

To configure a device group's properties such as vlan, IP address etc, double-click the device group (or alternatively use the right-click context menu). You will be presented with the Device Configuration Dialog Box where you can configure the various attributes of the device group.

![Device Configuration Dialog](images/deviceConfig.png)

To delete a device group, select the device group(s) and then goto File | Delete Device Group (alternatively use the right-click context menu)

NOTE: Unlike streams, the order of device groups does not matter.

**IMPORTANT**: The agent sends device group configuration information to the controller only when you click the "Apply" button. So if you add/delete/edit device groups but forget to click "Apply", your changes won't be reflected.

To see how the configured device groups are expanded to multiple devices, see [Device Information](#device-information)

## Device Information ##
Click on the _Information_ radio button to see a list of expanded device groups with one device per row. This information is fetched from the controller, so make sure you click "Apply" if you don't see any information here.

![Device List](images/deviceList.png)

To view the ARP/NDP cache corresponding to each device, click on the ARP/NDP column corresponding to the device

![Device ARP List](images/deviceArpList.png)

Click on the ![](https://github.com/pstavirs/ostinato/blob/master/client/icons/refresh.png) _Refresh_ button to fetch updated information from the Controller. Note that this just fetches information and does not trigger ARP/NDP resolution.

To trigger ARP/NDP resolution, use the ![](https://github.com/pstavirs/ostinato/blob/master/client/icons/neighbor_resolve.png) _Resolve Neighbors_ button in the Statistics Window (see [Statistic Window Actions](#actions-1))

# Statistics Window #
The most important thing about using this window is that **ALL** the toolbar buttons (except `Clear All Stats`) operate on the port(s) selected in the statistics window itself (not the port selected in the ports list). If no ports are selected, no operation will be performed.

A port in the statistics window is deemed to be "selected" only when the **full column** is selected - you can do that by clicking on the "heading row" of the port. See the image below for the right way to select a port -

![StatsWin - Select Port](images/statsWinSelectPort.png)

## Actions ##
| Icon | Action | Description |
|:-----|:-------|:------------|
| ![](https://github.com/pstavirs/ostinato/blob/master/client/icons/control_play.png) | Start Transmit | Starts packet transmit on selected port(s) |
| ![](https://github.com/pstavirs/ostinato/blob/master/client/icons/control_stop.png) | Stop Transmit | Stops packet transmit on selected port(s) |
| ![](https://github.com/pstavirs/ostinato/blob/master/client/icons/portstats_clear.png) | Clear Stats | Clears statistics on selected port(s) |
| ![](https://github.com/pstavirs/ostinato/blob/master/client/icons/portstats_clear_all.png) | Clear All Stats | Clears statistics on all displayed ports (_ver 0.6 and earlier_: all ports - displayed and hidden)
| ![](https://github.com/pstavirs/ostinato/blob/master/client/icons/sound_none.png) | Start Capture | Starts packet capture on selected port(s) | 
| ![](https://github.com/pstavirs/ostinato/blob/master/client/icons/sound_mute.png) | Stop Capture | Stops packet capture on selected port(s) |
| ![](https://github.com/pstavirs/ostinato/blob/master/client/icons/magnifier.png) | View Capture | View captured packets on selected port(s) |
| ![](https://github.com/pstavirs/ostinato/blob/master/client/icons/neighbor_resolve.png) | Resolve Neighbors | Resolve Device Neighbors on selected port(s) |
| ![](https://github.com/pstavirs/ostinato/blob/master/client/icons/neighbor_clear.png) | Clear Neighbors | Clear Device Neighbors on selected port(s) |
| ![](https://github.com/pstavirs/ostinato/blob/master/client/icons/portstats_filter.png) | Configure View | Select which port(s) to display in which order in the Statistics Window |

# Save and Restore a Session #
Starting version 0.8, you can save the entire session from the GUI to a file. A session includes all the currently connected port groups, all the ports within each portgroup, all the streams and device groups within each port. However, if one or more ports (in any port group) is reserved, only ports reserved by the current user will be saved. To save a session, goto File | Save Session.

A saved session file can be opened to restore the session. The GUI will add all the port groups saved in the session file, connect to each port group, restore the saved ports and their streams and device groups from the file. This will overwrite any previous configuration on that port. However, if a port is currently reserved by another user, it will not be overwitten with the new configuration from the file. A port not saved in the file will also retain its configuration as before opening the session file. To restore a session, goto File | Open Session.
