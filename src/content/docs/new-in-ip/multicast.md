---
title: Multicast & IGMP
description: How IP multicast works, why ST 2110 depends on it, and what IGMP does to keep traffic controlled on broadcast networks.
---

IP multicast is the delivery mechanism that makes ST 2110 practical at scale. Rather than sending separate copies of a video stream to each receiver (unicast), a source sends one stream to a multicast group address and the network delivers it only to the switches and interfaces that have subscribed. IGMP (Internet Group Management Protocol) is how receivers tell the network which groups they want. This page covers multicast addressing, the role of IGMP snooping on managed switches, SSM (Source-Specific Multicast), and common failure modes when multicast is misconfigured.

Content is being written. Check back soon or [contribute on GitHub](https://github.com/Xpycode/2110-Toolkit).
