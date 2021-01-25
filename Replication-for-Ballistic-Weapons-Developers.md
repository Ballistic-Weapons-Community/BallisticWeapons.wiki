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

Note that while most, if not all, actors on an Unreal dedicated server have the role ROLE_Authority (because the server itself is the ultimate authority over the game), this role is _not exclusive to Actors on the server;_ it is possible for Actors on clients to have the role ROLE_Authority as well, either by spawning an Actor on the client, by performing what is known as a _tear off_ on a simulated proxy. We'll look at this later on.

An Actor's RemoteRole should **not** be set to ROLE_Authority in the default properties.

### ROLE_SimulatedProxy 

An Actor can only have this role on networked clients. **ROLE_SimulatedProxy** indicates, as the name implies, that an Actor is a "simulated proxy" of the version of that Actor which exists on the server. This means that it is a client-side representation of its corresponding Actor on the server, and its job is to simulate everything that Actor does that might be relevant to the player, such as taking damage, playing sounds, etc, so that the player perceives the game correctly.

**Actors which are simulated proxies are subject to restrictions.** They are not permitted to execute any of their member functions unless they are marked with the **simulated** keyword. Any function which must be runnable by a simulated proxy Actor **must be marked as simulated.** 

Weapons and Attachments are the most common examples of simulated proxies in Ballistic Weapons.

### ROLE_None

**ROLE_None** means that the Actor is not replicated at all. An Actor will never have this role directly. This role is set as the Actor's RemoteRole to indicate that the Actor is not replicated. 

# Replication in the UnrealScript Language

As previously mentioned, when sending data between the server and the client, or the client and the server, we use Actor classes. An Actor class contains variables and functions. Using a **replication definition**, we can mark functions and variables that we wish to be sent from the client to the server, or vice versa. We use the replication definition to set conditions under which data and functions can be replicated.

Before exploring replication definitions, we will discuss the types of replication in UnrealScript.

## Types of Replication

Unreal Engine 2 supports two types of replication: variable replication and function replication.

### Variable Replication

Variable replication, also known as **state synchronization**, is when the engine synchronizes the values of an Actor's variables from the authoritative instance of the Actor (the one with ROLE_Authority) to the proxy instances (the ones with ROLE_SimulatedProxy). 

**Variable replication only works in one direction.** You cannot replicate variables from client proxy Actors to the authoritative instance of the Actor on the server.

Variable replication is **always reliable.** This means when a variable is changed on the server, it is guaranteed that the client will eventually receive the latest value of the variable. It is _not_ guaranteed that the client will receive all of the interim states of the variable - only that it will eventually receive the latest one.

### Function Replication

Function replication, also known as **remote procedure calling**, is when UnrealScript code calls a certain function, and instead of that function being called on the local Actor which exists on the local machine, it is dispatched across the network to be executed on the remote Actor on the remote machine.

**Note that when a function is replicated from one side to the other, it is _not_ called locally.** If an Actor on the server calls some function called **Boom()**, and that function is marked as replicated to clients, the function is called on the clients, but *not* on the server.

**Function replication is bidirectional, but special rules apply when replicating from the client to the server.** To prevent abuse, only Actors which are owned (either directly or ultimately) by the local player for a client are allowed to replicate functions to the server.

Function replication can be **reliable or unreliable.** Like variables, reliable functions are guaranteed to be received by the client. If the function call is lost on the network, it will be retried. Unreliable functions, however, offer no such guarantees, and can be lost on the network.

### Function Replication in Instant Action

In offline games, **all replicated functions are called directly on the local machine.** Certain patterns for replication need to account for this behaviour to avoid duplication bugs.

## Replication Definitions

We mark variables and functions for replication by using a **replication definition.** This is a block, which comes immediately after all variables have been declared in an Actor class, which specifies which variables can be replicated, and under what conditions.

An example Actor with a replication block is below:

```
class Car extends Actor;

var bool       bDriving;
var float      WheelCoefficient;

replication
{
reliable if (ROLE == ROLE_Authority) // replicated from actor with ROLE == ROLE_Authority - from the server to the client
    bDriving;
unreliable if (Role < ROLE_Authority) // replicated from actor with Role < ROLE_Authority - from the client to the server
    Horn;
}

simulated function Horn()
{
   Log("Horn!");
}

defaultproperties
{
   RemoteRole=ROLE_SimulatedProxy // this Actor creates a simulated proxy of itself on network clients
}
```

The replication block begins with the word "replication", and contains a series of statements of the form **reliable if (_conditions_)** or **unreliable if (_conditions_)** followed by the name of the variable or function to replicate.

**reliable** means that any data will be resent if it is lost on the network. **unreliable** means that no retries will be attempted if data is lost. Note that **unreliable** has no effect when specified for variables.

The "if" statement must contain a role comparison and may also contain any other valid UnrealScript condition. If the statement evaluates to "true", the data is considered valid for replication. 

As an example, the Horn function of Car will be replicated to the server when called on the client, because the client's Role is ROLE_SimulatedProxy, less than ROLE_Authority. However, if Horn() is lost over the network, it will not be resent, so there's no guarantee that the server will execute Horn(). 

## The Importance of PostNetBeginPlay()

The Unreal Engine works by processing state in time intervals called **ticks**. When you create an Actor on the server, **it is not replicated until the end of the current network tick.** This means you have a considerable period of time to change any variables of the Actor before it is replicated to clients. Any variable changes before this **initial replication** comprise what is known as the Actor's **initial state.** Any variable changes after this tick are **not** part of the initial state.

All Actors have various event functions called at different stages of their lifetime, such as **PreBeginPlay()**, **BeginPlay()**, **PostBeginPlay()** and **PostNetBeginPlay()**. **PostBeginPlay()** and **PostNetBeginPlay()** are very commonly used to set up Actors. The distinction between these two functions becomes important in network play.

When an Actor is replicated to clients, the proxy of the Actor is not immediately initialized with all of the changes from the **initial state**. This may take some time. On clients, **PostBeginPlay()** is called when a proxy Actor has been created, but the initial state has **not** been set, and the Actor might have its default values. **PostNetBeginPlay()** is called when the proxy Actor has been updated with its initial state. **Be sure not to rely on any data replicated from the server in PostBeginPlay().**

## PostNetReceive()

When replicating variables, you can request that Unreal generate a notification for you when a network client receives an update. This is called **net notification**. 

If an Actor class has **bNetNotify** set to True, then the function **PostNetReceive()** will be called whenever a variable receives an update. However, **PostNetReceive()** provides no information to tell you which variable changed or even how many variables changed. You will have to check every single replicated variable against its last known value in order to determine whether or not it has changed.

### Purpose of PostNetReceive()

While this pattern is clunky, it has two main advantages:

* Using PostNetReceive rather than replicating functions to the client makes it more difficult to make errors that would affect Instant Action. In single player games, PostNetReceive is not called, as no replication is performed. Conversely, if functions that would normally be replicated to the client are called in single player, they will execute directly. This isn't always desirable, and when it is not, it requires you to check within certain client-replicated functions that they are being called on a client, and not in single player.
* It can be more efficient than using function calls when variables change very frequently. 

This pattern is used by numerous BallisticWeapons and by BallisticAttachments (the third-person Actors representing a player's weapon), and must be understood.

### Do Not Use ".default" To Implement PostNetReceive

Some code performs this check by checking the default value of a replicated variable with its current value, and updating the default if the values differ. **Do not do this,** as the defaults are shared between all instances of the same class, and changing them in this way will cause problems. Always create a shadow variable (for example, OldFireCount for a variable called FireCount) for this purpose.

## Tearing Off

Sometimes, you will want to break the connection between the proxy and authoritative versions of an Actor, and have the proxy Actor become an independent, authoritative Actor on the client. This is useful under the following conditions:

- You wish to replicate an Actor with some initial state, and then have the Actor behave predictably on the client with no further input from the server. A good example of this is with projectiles.
- You have an Actor which needs to perform some effect when it is destroyed, but the server is destroying the Actor and propagating the destruction even before your destruction code can run on the client. An example of this is guided G5 rockets.
- An Actor which was previously performing proxy duty has reached a period of its life in which it no longer needs to simulate the authoritative Actor in order to maintain the player's game experience, and should act independently. An example is player pawns, which have their connection broken when the player dies, allowing the client to simulate the ragdoll independently of the server.

### bTearOff

Unreal allows you to break the channel between a proxy Actor and its authoritative Actor by setting the variable **bTearOff** to True. At the end of the next network tick, the channel between the client proxy and the authoritative server version is closed, and the proxy acquires ROLE_Authority, becoming an independent, authoritative copy of the Actor. The client Actor will then be able to call any of its functions, not only simulated ones, and it becomes the client's responsibility to manage that Actor. 

Note that authoritative projectiles on the client will not inflict damage on simulated proxies, because the damage functions of those proxies are not simulated, but they can damage other client-authoritative Actors.

### TornOff()

When an Actor is torn off, the **TornOff()** event function is called. This can be useful to set up autonomous behaviour when a connection is severed, such as ragdoll simulation for a dead player pawn, or an explosion for a guided projectile such as a G5 rocket.

### bNetTemporary

The variable **bNetTemporary**, if set, will cause an Actor to automatically be torn off when initial replication is complete. This is set by default for Ballistic projectiles. If you are creating guided rockets or other projectiles which need to maintain a server connection, set bNetTemporary to False in the default properties.

# Actor Implementations

Because Actors are the only means of transferring data between the server and the client, you will see numerous individual types of replication implemented using them. Some examples of Actor replication implementations include:

### Proxy

An Actor class which represents some visible entity on the server, and replicates data from the server to the client in order to update clients of changes to that entity. 

An example is a replicated enemy player, which receives updates about jumps, move directions, dodging, etc, to simulate the presence of that enemy player on the client. Proxy is the most common implementation.

### Independent Simulations

An Actor class with bNetTemporary set, which is replicated to the client with some initial state, and then has its connection to the server immediately broken. 

The main examples of independent simulations are projectiles, but this pattern can also be used to implement various additional concepts, such as explosions at a target point.

### Information 

An Actor class which exists to hold information, and replicates data from the server to the client so that the information is the same between both. These Actors often have **bAlwaysRelevant** set. The effect of bAlwaysRelevant will be explained later.

An example of this is the PlayerReplicationInfo class, which players have, and holds information about score, deaths, kills, etc. The game changes variables in the server version of the PlayerReplicationInfo, and they are sent to the client. The scoreboard can then read the PlayerReplicationInfo for the data.

### Transient Setup

An Actor class which exists only for a short period of time, to perform some setup of an effect on a client, either with or without replicating any additional data. In this pattern, we're using replication to create an instance of the class on the clients, and then doing work with that class without relying on any more replication. 

Examples include the FireControl and AcidControl classes in Ballistic Weapons, which are created and used to replicate spawn locations for the fire or acid pools.

# Actor Relevance

## Overview

Network programming is all about efficiency. Connection bandwidth and download rates are limited, so we wish to send as little data to clients as possible. Games of Unreal can be full of action, and not all of that action will be interesting to the player. Events such as shots, damage, explosions, etc. can happen in places where a player cannot see or hear them, but without a filtering step, the network code would send these events to all of our clients, regardless of whether or not the event was actually relevant to the player at the time. This results in bandwidth wastage.

Unreal deals with this through the concept of **Actor relevance.** The Unreal Engine checks on the server side, based on various factors, whether a particular Actor or event is **relevant** to a particular player's game experience. If it is not, that Actor will not be replicated to the player's client, and any existing proxy representing the Actor will be removed. **No data can be sent to the client through that Actor while it is not relevant** - as far as that client is concerned, the Actor no longer exists.

For an example of how this works, the Unreal Engine can stop replicating other players based on whether they are in a different zone than the player, or whether they are completely hidden behind geometry and not making any noise. Enemy players thus are replicated and removed repeatedly during a match, and when they are not relevant, we don't receive information about them.

## Why do I need to care about this?

Not understanding that relevance exists can cause problems when you attempt to use Actors for certain purposes. 

For example, you may want to use an Actor to generate an effect which is visible from some distance away, such as a shockwave, a large explosion or a beam shot. However, if the Actor is not relevant to a certain player at the time when you attempt to generate the effect (because it's too far away, behind a wall, etc), **no data will be sent,** and so no effect will be displayed.

As another example, you may want to use a particular Actor to control the setup of some fires or patches of acid on the ground. However, depending on where you spawn that control Actor (in the void, behind a wall, etc), it may not be relevant at all to most, if not all, of the enemy players, and those players will not see any fires or acid patches if they enter the area. However, they will still take damage, because those Actors still exist on the server - they're just not being replicated.

## The coarse solution

Unreal allows you to override the relevance check in a very coarse manner by setting an Actor property named **bAlwaysRelevant**. While this is set, the Actor is always considered to be relevant, and all of its updates and events will be received and processed. 

**This setting should be used with care.** It is necessary for Actors whose purpose is to allow for communication between the server and the client (such as the Actors which are responsible for sending Loadout information to the server and receiving updates back) or to perform setup of effects (such as Fire Controls and Acid Controls), but it should not be set for convenience, as it bypasses network optimizations.

There is another property, called **bOnlyRelevantToOwner**. If this property is set, the Actor will only be considered relevant to, and thus replicated to, the player who owns it. This should also be used for Actors which are used as a communication channel between a client and the server.