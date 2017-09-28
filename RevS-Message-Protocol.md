## Intro
**RevS Message Protocol(RSMP)** is a messaging protocol that all RevS apps should use.The purpose of this protocol is to set up a shared specification between apps.

## Format
All messages should use this format: **ID{identifier}ARG{argument1[;]argument2[;]argument3...}PIP{privateIP}**  

## Encoding
All messages should be encoded in UTF8 encoding.