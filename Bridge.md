
Bridges is the class used by CheapNet to communicate between server and client.

# API

## Firing

`Bridge:FireToClients(...unknown): PacketFilterable` [SERVER]  
Sends the given values to the provided clients with PacketFilterable.

`Bridge:FireAllClients(...unknown): PacketFilterable` [SERVER]  
Sends to all clients, PacketFilterable by default starts with all Players included.

`Bridge:FireServer(...unknown): ()` [CLIENT]  
Sends the given data to the server.

## Middleware

`Bridge:SetInboundMiddleware({(...any) -> (...any)}): ()`  
Overwrites the existing inbound middleware and calls the given middleware in the order of the array.
Inbound middleware is called when we receive a packet and must pass the `after_middleware_test` if there is one.

`Bridge:SetOutboundMiddleware({(...any) -> (...any)}): ()`  
Overwrites the existing outbound middleware and calls the given middleware in the order of the array.
Outbound middleware is called before we send a packet and can modify the values we send.

## Identifiers

Each bridge's local identifiers are unique.

> ⚠ Warning
> Identifiers are not cleared and may cause a memory leak if left unchecked.
> Make sure that the identifiers that you create are permanent and will always remain in memory.

`Bridge:GetLocalIdentifier(value: unknown): Identifier  
Returns a identifier associated with the value. This lets you save bandwidth when you send large data that is always equal as identifiers only send this to the client once. When sending tables, make sure you send the same table and that the contents are immutable, as identifiers do not update this data. When called on the client, it may yield.

`Bridge:FromLocalIdentifier(identifier: Identifier): unknown`  
Returns the stored value inside the Identifier.

## Receiving

`Bridge.OnServerReceive: RBXScriptSignal<Player, ...unknown>` [SERVER]  
Fired whenever the server receives a packet.

`Bridge.OnClientReceive: RBXScriptSignal<...unknown> [CLIENT]  
Fired whenever the client receives a packet.

`Bridge:eachC(): () -> (number, ...unknown)` [CLIENT]  
When called, we begin tracking the packets that are received on the client and will return them the next frame. This should be repeatedly called as long as the game runs. Every time it's called, we clear the packets.

`Bridge:eachS(): () -> (number, Player, ...unknown)` [SERVER]  

When called, we begin tracking the packets that are received on the server and will return them the next frame. This should be repeatedly called as long as the game runs. Every time it's called, we clear the packets.

# Iterating
Since CheapNet was designed to be used in a ECS, bridges provide iterators that can be used to iterate over all the packets received in a frame. 
This is more performant as signals use threads to make sure we aren't getting blocked.

Here is a example to show how to iterate over packets on the client.
```lua
for _, a, b in Bridge:eachC() do
    -- do stuff
end
```

The iterator functions only iterates over packets that are fired between the last time the code calls it and the next call.
