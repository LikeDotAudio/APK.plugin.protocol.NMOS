# Development ideas in PLUGIN.NMOS

← [Notes and Ideas](INDEX.md) · [Wiki home](../README.md) · [Repo README](../../README.md)

These are directions that the code and its history show. This page holds no to-do list. Roadmap items live only in the monorepo `roadmap.htm`.

## One discoverer, one controller

The registry agent moved out to its own plugin. The two meet only in the bus table, where `role` separates their rows.

## A registry two subnets away

IS-04 asks for unicast DNS-SD as well as multicast. The library walks PTR, SRV and TXT against a named resolver, which the AMWA test needs.

*Part of APK.audio. MIT Licence.*
