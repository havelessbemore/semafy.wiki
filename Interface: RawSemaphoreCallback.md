# Interface: RawSemaphoreCallback

Defines the arguments to expect in a callback function passed to [RawSemaphore](../wiki/Class:%20RawSemaphore) methods.

## Callable

▸ **RawSemaphoreCallback**(`error`: *undefined* \| [*SemaphoreError*](../wiki/Class:%20SemaphoreError), `semaphore`: [*RawSemaphore*](../wiki/Class:%20RawSemaphore)): *void*

Defines the arguments to expect in a callback function passed to [RawSemaphore](../wiki/Class:%20RawSemaphore) methods.

#### Parameters:

| Name | Type | Description |
| :------ | :------ | :------ |
| `error` | *undefined* \| [*SemaphoreError*](../wiki/Class:%20SemaphoreError) | A [SemaphoreError](../wiki/Class:%20SemaphoreError) if the semaphore could not be acquired. Otherwise, this is `undefined` |
| `semaphore` | [*RawSemaphore*](../wiki/Class:%20RawSemaphore) | The semaphore being acquired |

**Returns:** *void*

Defined in: [src/rawSemaphore.ts:10](https://github.com/havelessbemore/semafy/blob/88e1a4a/src/rawSemaphore.ts#L10)
