# Type-V Promises

## Quick Overview:
Promises can be created via API only. Meaning there is no VM instruction that creates a promise. The reason for this is that promises are created when an actual async task is spawned, for example, a `fs-write`.

The same logic applies for resolving promises. A promise is resolved within the API itself, there is no VM instruction for interacting with the promise structure itself.

Promises can be assigned a callback function as well, so this callback is executed when the promise is initially resolved.

Promises can be awaited, meaning the active execution core is halted until the promise is resolved.

## Promises Instruction Set


### `OP_PROMISE_SET_CB`
Usage: `OP_PROMISE_SET_CB dest: Rm (new promise dest), promise: Rm, cb: Rm`

Assigns a callback `cb` to a given promise `promise`, returning a new promise, storing it in the `dest` argument.


### `OP_PROMISE_AWAIT`
Usage: `OP_PROMISE_AWAIT promise: Rm`
Halts current core until the promise `promise` is fulfilled.

### `OP_PROMISE_AWAIT_VAL`
Usage: `OP_PROMISE_AWAIT_VAL dest: R, promise: Rm`
Awaits a promise `promise` and reads its value into `dest`. The operations stores the value as 64bits.
