When you `require` CheapNet, CheapNet by default starts running code that is required for it to function. This includes listening for events.

## Constructors

`CheapNet.new(bridge_key: string, before_middleware_test: ((...unknown) -> boolean)?, after_middleware_test: ((...unknown) -> boolean)?): Bridge`  
This creates a new Bridge that lets you send events to the client or server.
You can provide a runtime typecheck function in `before_middleware_test` and `after_middleware_test` to make sure everything is a given type.
If `after_middleware_test` is not used, we use the type of `before_middleware_test`.


`CheapNet.LeakyBucket.new(drain: number, max: number)`  
Creates a leaky bucket that slowly drains by the drain amount overtime. When above max, it overflows.

## Identifiers

`CheapNet.GetGlobalIdentifier(value: unknown): Identifier`  
Returns the global identifier associated with the value.
This lets you save bandwidth when you send large data that is always equal as identifiers only send this to the client once.
When sending tables, make sure you send the same table and that the contents are immutable, as identifiers do not update this data.
When called on the client, it may yield.

> ⚠ Warning  
> Identifiers are not cleared and may cause a memory leak if left unchecked.  
> Make sure that the identifiers that you create are permanent and will always remain in memory.

`CheapNet.FromGlobalIdentifier(identifier: Identifier): `  
Returns the stored value inside the Identifier.

 ## Integer Packing

`CheapNet.pack(integer: number, unsigned: boolean?): string`  
Packs a integer into a string with binary.

`CheapNet.unpack(integer: string, unsigned: boolean?): number`  
Unpacks the string into a integer.