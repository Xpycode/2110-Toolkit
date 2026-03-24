---
title: PTP Timing
description: How Precision Time Protocol (IEEE 1588) replaces genlock in ST 2110, including grandmaster hierarchies, SMPTE ST 2059, and common timing pitfalls.
---

PTP (Precision Time Protocol, IEEE 1588) is the timing foundation of ST 2110. Every device in a 2110 facility synchronises its clock to a PTP grandmaster, achieving sub-microsecond accuracy across the network — far tighter than genlock. SMPTE ST 2059 defines the broadcast-specific PTP profile, locking PTP epochs to video frame boundaries. This page covers the grandmaster/boundary clock/slave hierarchy, how to verify PTP lock, what happens when timing fails, and the practical differences between ST 2059-1 and ST 2059-2.

Content is being written. Check back soon or [contribute on GitHub](https://github.com/Xpycode/2110-Toolkit).
