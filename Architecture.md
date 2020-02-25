# Architecture Objectives
Only some features of the architecture shown are currently implemented. Specifically, what is currently *not* implemented includes:
* using a typed state shape to auto convert from string representations to other JS primitives
* support for joining linked records into nested state shapes
* having a local database to persist records across sessions

## Data Flow
![](https://s3-us-west-1.amazonaws.com/openpeernetwork.com/arch1.png?1)

This illustrates how data will flow from backend to frontend and back.

## Component Diagram

Each piece of the architecture interfaces with the others using a pub/sub pattern.
![](https://s3-us-west-1.amazonaws.com/openpeernetwork.com/pubsub_arch.png?1)

## Data Storage and Transformations

![](https://s3-us-west-1.amazonaws.com/openpeernetwork.com/data_storage_structures.png?1)