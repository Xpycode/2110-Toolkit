---
title: Network Architecture
description: How leaf-spine network topology works and why it is the standard architecture for ST 2110 broadcast IP facilities.
---

Traditional broadcast facilities use point-to-point SDI cabling with no particular network topology. A 2110 facility is a network, and network design choices have direct consequences for reliability, latency, and multicast performance. The leaf-spine (also called Clos) architecture is the standard approach: a layer of access (leaf) switches connects equipment, and a layer of aggregation (spine) switches interconnects the leaves with high-bandwidth uplinks. This page explains why leaf-spine is preferred over three-tier architectures, how to size links for uncompressed video loads, and where redundancy fits in.

Content is being written. Check back soon or [contribute on GitHub](https://github.com/Xpycode/2110-Toolkit).
