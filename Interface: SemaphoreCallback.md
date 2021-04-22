# Interface: SemaphoreCallback

Defines the arguments to expect in a callback function passed to [Semaphore](../wiki/Class:%20Semaphore) methods.

## Callable

▸ **SemaphoreCallback**(`error`: *undefined* \| [*SemaphoreError*](../wiki/Class:%20SemaphoreError), `lock`: [*SemaphoreLock*](../wiki/Class:%20SemaphoreLock)): *void*

Defines the arguments to expect in a callback function passed to [Semaphore](../wiki/Class:%20Semaphore) methods.

#### Parameters:

| Name | Type | Description |
| :------ | :------ | :------ |
| `error` | *undefined* \| [*SemaphoreError*](../wiki/Class:%20SemaphoreError) | A [SemaphoreError](../wiki/Class:%20SemaphoreError) if the semaphore could not be acquired. Otherwise, this is `undefined` |
| `lock` | [*SemaphoreLock*](../wiki/Class:%20SemaphoreLock) | A [SemaphoreLock](../wiki/Class:%20SemaphoreLock) to the [Semaphore](../wiki/Class:%20Semaphore) being acquired. If acquired, the lock will be locked. Otherwise, the lock will be unlocked. |

**Returns:** *void*

Defined in: [src/semaphore.ts:11](https://github.com/havelessbemore/semafy/blob/fa57329/src/semaphore.ts#L11)
