This page will serve as an overview of how replication works and what it is for in the context of development for Ballistic Weapons.

# Overview

The Unreal Engine uses a client-server model for networked play. There is a server, which is the ultimate authority over all game elements and holds the complete state of the game, and there are clients, which hold a partial copy of the game state. For reasons of bandwidth, clients are provided only with the information that they need to _simulate_ the state of the game as it exists on the server. The server, conversely, receives only the information from clients which is necessary to process any requested changes in their game state, such as firing a weapon, reloading, or moving. The process of deciding what information should be shared between the server and a client, or a client and the server, and the methods for doing so, are termed **replication.**

# Actors

Replication is accomplished in Unreal through the use of **Actors**, which are a type of Unreal class. The Actor class provides the framework that is necessary for replication. Because of this, only subclasses of Actor can be replicated.

When an Actor is created on the server, then depending on its configuration, it may be **replicated;** this means that its initial state is copied to one or more networked clients, and a version of that Actor is created on those clients. The game maintains what is known as a **channel** between the "authoritative" Actor on the server and the "proxy" Actor on the client(s). This channel is used by the game to send data in both directions, so that the server can update the proxy with any changes in state, and the proxy may update the server if it needs to make a request, such as a weapon requesting a reload. Whether or not this replication happens, and the rules for the proxy Actor, are both controlled by the concept of **Role.**

## Actor Roles

Every Actor that exists in the game, whether on a client or a server, has a **Role.** This is an enumerated constant. An Actor's Role determines the following:

* Whether or not the Actor is replicated
* Which functions the Actor is permitted to run

Actors also have a **RemoteRole**. For the server, this is the role the Actor has on clients. For the client, it's the role the Actor has on the server.

In an Actor's default properties, the Role and RemoteRole correspond to the server role and the client role respectively.

The following Actor roles are relevant to Ballistic Weapons development:

### ROLE_Authority

An Actor which has its Role set to **ROLE_Authority** is considered to be authoritative over its own state, and is permitted to execute any of its member functions. 

Note that while most, if not all, actors on an Unreal dedicated server have the role ROLE_Authority (because the server itself is the ultimate authority over the game), this role is _not exclusive to Actors on the server;_ it is possible for Actors on clients to have the role ROLE_Authority as well, by performing what is known as a _tear off._ We'll look at this later on.

An Actor's RemoteRole should **not** be set to ROLE_Authority in the default properties.

### ROLE_SimulatedProxy 

An Actor can only have this role on networked clients. **ROLE_SimulatedProxy** indicates, as the name implies, that an Actor is a "simulated proxy" of the version of that Actor which exists on the server. This means that it is a client-side representation of its corresponding Actor on the server, and its job is to simulate everything that Actor does that might be relevant to the player, such as taking damage, playing sounds, etc, so that the player perceives the game correctly.

**Actors which are simulated proxies are subject to restrictions.** They are not permitted to execute any of their member functions unless they are marked with the "simulated" keyword.

### ROLE_None

**ROLE_None** means that the Actor is not replicated at all. An Actor will never have this role directly. This role is set as the Actor's RemoteRole to indicate that the Actor is not replicated. 


The concept of 

Variables and functions within an Actor can be listed within what is known as a _replication definition._ This definition supplies the engine with information about how and when to transfer data between the server and the client.

# Types of Replication

Unreal Engine 2 supports two types of replication: variable replication and function replication.

## Variable Replication
Variable replication

 