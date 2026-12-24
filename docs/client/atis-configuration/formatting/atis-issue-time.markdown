---
layout: home
title: ATIS Issue Time
parent: Formatting
nav_order: 1.5
---

# ATIS Issue Time

The ATIS issue time is the time the ATIS was issued or updated. It may differ from the observation time when the ATIS changes between METAR reports, for example after a runway or controller change. To include this information in the Preset ATIS template, use the `[ATIS_TIME]` variable.

* `{time}` ... Represents the ATIS issue time (e.g. 0153)
* `{hour}` ... Indicates the hour portion of the time (e.g. 01)
* `{minute}` ... Indicates the minute portion of the time (e.g. 53)
* `{day}` ... The day of the month of the ATIS issue time (e.g. 16)

![ATIS Issue Time](/assets/images/Formatting_AtisIssueTime.png)
