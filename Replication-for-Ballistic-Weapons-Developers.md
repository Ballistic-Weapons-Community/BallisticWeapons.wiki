This page will serve as an overview of how replication works and what it is for in the context of development for Ballistic Weapons.

# Overview

The Unreal Engine uses a client-server model for networked play. There is a server, which is the ultimate authority over all game elements and holds the complete state of the game, and there are clients, which hold a partial copy of the game state. For reasons of bandwidth, clients are provided only with the information that they need to _simulate_ the state of the game as it exists on the server. The server receives information from clients which is necessary to process any requested changes in their game state, such as firing a weapon, reloading, or moving. The process of deciding what information should be shared between the server and a client, or a client and the server, and the methods for doing so, are termed **replication.**

# Basic Mechanics

## Actors

Replication is accomplished in Unreal through the use of Actors, which are a type of Unreal class. Actor provides the framework and variables necessary to implement replication, so only subclasses of Actor can be replicated.

### Actor Roles

Every Actor that exists in the game, whether on a client or a server, has a Role. This is an enumerated constant. An Actor's Role determines how it is replicated. The following roles are relevant to Ballistic Weapons development:

* **ROLE_Authority:** An Actor which has ROLE_Authority set is considered to be authoritative over its own state. It can make autonomous decisions, run any function and in general, perform whatever action it wishes without restriction or interference. Note that while most, if not all, actors on an Unreal dedicated server have the role ROLE_Authority (because the server itself is the ultimate authority over the game,) this role is _not exclusive to Actors on the server;_ it is possible for Actors on clients to have the role ROLE_Authority as well. We'll look at this later on.

The concept of 

Variables and functions within an Actor can be listed within what is known as a _replication definition._ This definition supplies the engine with information about how and when to transfer data between the server and the client.



# Types of Replication

Unreal Engine 2 supports two types of replication: variable replication and function replication.

## Variable Replication
Variable replication

 