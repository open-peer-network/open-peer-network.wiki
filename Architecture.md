# Architecture Objectives
Only some features of the architecture shown are currently implemented. Specifically, what is currently *not* implemented includes:
* using a typed state shape to auto convert from string representations to other JS primitives
* support for joining linked records into nested state shapes
* having a local database to persist records across sessions

## Data Flow
![](https://s3-us-west-1.amazonaws.com/openpeernetwork.com/arch1.png)

This illustrates how data will flow from backend to frontend and back.

## Component Diagram

Conceptually, the pieces of the architecture all interface with each other using the pub/sub pattern.
![](https://s3-us-west-1.amazonaws.com/openpeernetwork.com/PubSub_Components_Arch.png)