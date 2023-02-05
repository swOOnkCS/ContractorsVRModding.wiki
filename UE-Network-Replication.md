Replication and Ownership are some of the most important concepts to understand when trying to make things work in UE with networking. Ever wonder why something works in Freeroam (where you are client AND server) but not in multiplayer? Replication is probably the answer.

Here's one of the best explanations I have found of these core concept, and it's definitely worth the read: [Cedric Neukirchen's UE4 Network Compendium](https://cedric-neukirchen.net/Downloads/Compendium/UE4_Network_Compendium_by_Cedric_eXi_Neukirchen.pdf)

A few important hints regarding these concepts:
* Only the owning client of an actor can call RPC events on the server (the chain of "Owner"'s has to lead back to the client's controller)
* Only the server can call MultiCast RPCs that go out to all clients. A client cannot directly talk to other clients.
* Some events are only triggered on the client or on the server. Use Print String when running in the editor to see which one it is.
* Depending where you are in the code, different methods are available to check if the code is running on the owning client, the local client or the server (e.g. "Switch Has Authority", "Is Locally Controlled", "Is Running On Player Machine", "Is Running On Dedicated Server", etc.)
* Actions like "Get Player Controller" that take a "Player Index" will return the local player controller when called with Player Index "0" on a client. But on the server Player Index 0 might be any of the connected Player Controllers.
* Only the server has access to all Player Controller objects. Clients only have access to their own local Player Controller
* If an actor or a component is not marked as "Replicates", each client and the server will have their own independent instance of it and changes won't be reflected on other clients or the server.