---
title: Traffic Shaping
description: What ST 2110-21 traffic shaping is, why uncompressed video bursts are a problem, and how narrow-linear and wide pacing modes work.
---

Uncompressed HD video at 1.5 Gbps sounds manageable until you look at packet-level timing: a single 1080i59.94 stream can produce short bursts that stress switch buffers far beyond the average bitrate. ST 2110-21 defines traffic shaping — rules for how senders must pace their RTP packets across the network. This page explains the difference between narrow-linear (N-LINEAR), wide (WIDE), and narrow (NARROW) pacing modes, what a compliant sender must do, and how to verify traffic shaping behaviour with a network analyser.

Content is being written. Check back soon or [contribute on GitHub](https://github.com/Xpycode/2110-Toolkit).
