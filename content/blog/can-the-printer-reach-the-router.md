---
title: 'Can the printer reach the router? Checking a network drawing'
date: '2026-12-30'
video: 'H5pHLcOSkI4'
summary: 'A network drawing can look right while one wrong digit keeps the printer off the network. CableOps checks the settings behind the drawing and names the fault.'
---

Here is a small office I invented for this: a router, a switch, an access point, two laptops and a printer. Every device is cabled or on Wi-Fi. The drawing looks fine.

The printer still cannot reach the router.

## What the picture hides

A drawing shows which port connects to which. It does not make you read every address. In this office the router's LAN address is `192.168.1.1/24`, one laptop is `192.168.1.21`, the other `192.168.1.22`, and the printer is `192.168.2.50`. One digit is wrong.

## What CableOps says

[CableOps](https://github.com/emon5122/cableops) is an open source network drawing tool I built. It keeps IP addresses on the ports, so it can check them. The Insights tab showed one issue:

> Printer port 1 IP 192.168.2.50/24 is not in subnet 192.168.1.0/24 (gateway: Router port 1)

Under Diagnostics there is a ping check. From the printer to the router it failed with "Destination host unreachable — different subnets with no router in path".

This is a check of the drawing and its settings. It does not send packets on your real network, so it is only as right as the values you put in.

## The fix

Right click the printer's port, open **IP Address**, change `192.168.2.50` to `192.168.1.50` and save. The issue disappears from Insights, and the same ping now says "Reply from 192.168.1.1: 2 hops".

## Links and a PDF

The Links tab lists every connection with its ports and addresses, and **Download PDF** saves that table as a report.

## Try it

The code is on [GitHub](https://github.com/emon5122/cableops) under the MIT license, and the README shows how to run it with Docker Compose. Besides the subnet check used here, the README lists duplicate IP checks, gateway analysis and forwarding diagnostics.

*The voice in the video is AI generated. Music: "Voxel Revolution" by Kevin MacLeod (incompetech.com), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*
