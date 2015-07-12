# Introduction #
Ostinato is an open-source, cross-platform network packet crafter/traffic generator and analyzer with a friendly GUI. Craft and send packets of several streams with different protocols at different rates. For the full feature list see [features](#features)

Ostinato aims to be "Wireshark in Reverse" and become complementary to Wireshark.

Here's a screencast showing basic usage -

<a href='http://www.youtube.com/watch?feature=player_embedded&v=On64lQYEFlY' target='_blank'><img src='http://img.youtube.com/vi/On64lQYEFlY/0.jpg' width='640' height=385 /></a>

# Features #
  * Runs on Windows, Linux, BSD and Mac OS X
  * Open, edit, replay and save PCAP files
  * Support for the most common standard protocols
    * Ethernet/802.3/LLC SNAP
    * VLAN (with QinQ)
    * ARP, IPv4, IPv6, IP-in-IP a.k.a IP Tunnelling (6over4, 4over6, 4over4, 6over6)
    * TCP, UDP, ICMPv4, ICMPv6, IGMP, MLD
    * Any text based protocol (HTTP, SIP, RTSP, NNTP etc.)
    * More protocols in the works ...
  * Set a value for any field of any protocol
  * Vary packet fields across packets at run time e.g. changing IP/MAC addresses
  * User provided Hex Dump - specify some or all bytes in a packet
  * User defined script to substitute for an unimplemented protocol (EXPERIMENTAL)
  * Stack protocols in any arbitrary order
  * Create and configure multiple streams
  * Configure stream rates, bursts, no. of packets
  * One client can control and configure multiple ports on multiple computers generating traffic
  * Multiple clients can share control over a single port on a single computer
  * Exclusive control of a port to prevent the OS from sending stray packets provides a controlled testing environment (_Windows only_)
  * Statistics Window shows realtime port receive/transmit statistics and rates
  * Capture packets and view them (needs Wireshark to view the captured packets)
  * Framework to add new protocol builders easily

Some screenshots (click to view larger image) -

| Main Window | Stream Configuration - Protocol Selection (Simple Mode) | Stream Configuration - Protocol Data |
|:-----------:|:-------------------------------------------------------:|:------------------------------------:|
|[![](http://wiki.ostinato.googlecode.com/hg/screenshots/thumbs/mainWin.png)](http://wiki.ostinato.googlecode.com/hg/screenshots/mainWin.png "Main Window") | [![](http://wiki.ostinato.googlecode.com/hg/screenshots/thumbs/scdProtoSimple.png)](http://wiki.ostinato.googlecode.com/hg/screenshots/scdProtoSimple.png "Stream Configuration - Protocol Selection (Simple mode)") | [![](http://wiki.ostinato.googlecode.com/hg/screenshots/thumbs/scdProtoData.png)](http://wiki.ostinato.googlecode.com/hg/screenshots/scdProtoData.png "Stream Configuration - Protocol Data") |
| **Stream Configuration - Stream Control** | **Stream Configuration - Packet View** | |
[![](http://wiki.ostinato.googlecode.com/hg/screenshots/thumbs/scdControl.png)](http://wiki.ostinato.googlecode.com/hg/screenshots/scdControl.png "Stream Configuration - Stream control") | [![](http://wiki.ostinato.googlecode.com/hg/screenshots/thumbs/scdPktView.png)](http://wiki.ostinato.googlecode.com/hg/screenshots/scdPktView.png "Stream Configuration - Packet View") | [More Screenshots ...](/pstavirs/ostinato/wiki/Screenshots) |

# Testimonials #
> _...thanks for developing ostinato: this was a really missing piece in the open-source networking world - **Luca Deri (ntop.org)**_ \[[Email](http://groups.google.com/group/ostinato/browse_thread/thread/65d891d995ddb747)\]

> _Before I go any further I need to give another shout out to an excellent open source piece of software I found. Ostinato turns you into a packet ninja. There’s literally no limit to what you can do with it. Without Ostinato I could have never gotten beyond this point - **Kristian Kielhofner ("Packets of Death" AstLinux, Star2Star)**_ \[[Blog](http://blog.krisk.org/2013/02/packets-of-death.html)\]

> _Napatech supports a number of open-source software applications that can also help customers accelerate their development ... Ostinato for Traffic Generation_ \[[Article](http://www.hpcwire.com/hpcwire/2011-02-15/napatech_releases_new_software_suite_for_network_appliances.html)\]

> _Ostinato is more stable [than similar tools] and has a more complete roadmap_ \[[Blog](http://www.iniqua.com/2010/12/09/packeth-vs-ostinato/?lang=en#comment-1796)\]

> _If your [sic] looking for GUI based packet generator then Ostinato is one of the best option_ \[[Blog](http://baluenigma.blogspot.com/2010/06/ostinato-packet-generater.html)\]

> _First - great program - and I'm so happy to see that it's actively being developed_ \[[Email](http://groups.google.com/group/ostinato/browse_thread/thread/5b1af73fe9e06c40/5b24e127be862db4?lnk=gst&q=it%27s+actively+being+developed#5b24e127be862db4)\]

> _Many thanks for developing this great software and giving good support_ \[[Email](http://groups.google.com/group/ostinato/browse_thread/thread/1955b62fbce4a994/003a664120e7a421?lnk=gst&q=great+software+and+giving+good+support#003a664120e7a421)\]

# News #
## June 2015 ##
 * Ostinato podcast with [@ecbanks](https://twitter.com/ecbanks) \[[Packet Pushers](http://packetpushers.net/pq-show-52-using-ostinato-to-craft-your-own-packets/)\]
 * 0.7.1 released \[[ChangeLog](http://code.google.com/p/ostinato/wiki/ChangeLog#2015-06-16_version_0.7.1)\]
 * 0.7 released \[[ChangeLog] (http://code.google.com/p/ostinato/wiki/ChangeLog#2015-06-09_version_0.7)\]

## December 2014 ##
 * vDrone - drone only appliance published

## August 2014 ##
 * [DPDK accelerated Ostinato](http://www.slideshare.net/pstavirs/dpdk-accelerated-ostinato) - Solo Prize Winner of 6WIND: Speed Matters DPDK design contest]

## July 2014 ##
 * 0.6 released \[[ChangeLog](http://code.google.com/p/ostinato/wiki/ChangeLog#2014-07-07_version_0.6)\]

[Older News](http://code.google.com/p/ostinato/wiki/News)

[![](http://twitter-badges.s3.amazonaws.com/t_mini-a.png)](http://www.twitter.com/ostinato) Follow Ostinato News on [Twitter](http://www.twitter.com/ostinato)

# Documentation #
 * [Quickstart](https://github.com/pstavirs/ostinato/wiki/UserGuide#quickstart) for the impatient
 * [User Guide](https://github.com/pstavirs/ostinato/wiki/UserGuide)
 * [User Guide](https://github.com/pstavirs/ostinato/wiki/UserGuide)
 * Writing a [script](https://github.com/pstavirs/ostinato/wiki/UserScriptHOWTO) to fill-in for an unimplemented protocol
 * Developers: read [Writing a Protocol Builder](https://github.com/pstavirs/ostinato/wiki/ProtocolBuilderHOWTO)

For more, go to the [Ostinato wiki](https://github.com/pstavirs/ostinato/wiki)

[Slides](http://www.slideshare.net/pstavirs/ostinato-fossin-2010) from the FOSS.IN 2010 Conference -

# Getting Ostinato #
Source and binary packages are available for several platforms/distros. See [Downloads](https://github.com/pstavirs/ostinato/wiki/Downloads)

# Mailing List #
For queries/bugs/feedback/suggestions, send an email to the mailing list - `ostinato@googlegroups.com`

You can also [join](http://groups.google.com/group/ostinato/subscribe) the mailing list or read the [archives](http://groups.google.com/group/ostinato/topics)

# Contributing to Ostinato #
You can contribute to Ostinato in several ways such as testing, reporting bugs, improving the documentation, spreading the word (blog, tweet, tell your friends and colleagues!), build/maintain packages for different platforms/distributions etc. - for all such contributions or any other ideas you may have, please send an email to ostinato at googlegroups dot com

For source code contributions (fixes/features etc.), see the Ostinato [wiki](https://github.com/pstavirs/ostinato/wiki) for -
 * [Build instructions](https://github.com/pstavirs/ostinato/wiki/BuildingFromSource)
 * [Coding Guidelines](https://github.com/pstavirs/ostinato/wiki/CodingGuidelines)
 * [Process and Licensing](https://github.com/pstavirs/ostinato/wiki/ContributingCodeToOstinato) information for code submissions
 * Documentation to [add support for a protocol](https://github.com/pstavirs/ostinato/ProtocolBuilderHOWTO)
