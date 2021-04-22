# Class: SemaphoreLock

Represents a lock (acquisition) on a semaphore.

Usage imposes the following restrictions:
1. A semaphore must first be acquired (locked) before it can be released (unlocked)
1. If locked, the lock can be unlocked once at most
1. Once unlocked, the lock is exhausted. If needed, a new lock must be acquired via the semaphore

## Constructors

### constructor

\+ **new SemaphoreLock**(`semaphore`: [*RawSemaphore*](../wiki/Class:%20RawSemaphore), `isAcquired?`: *boolean*): [*SemaphoreLock*](../wiki/Class:%20SemaphoreLock)

#### Parameters:

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `semaphore` | [*RawSemaphore*](../wiki/Class:%20RawSemaphore) | - | The semaphore being locked |
| `isAcquired` | *boolean* | true | Whether or not the semaphore is acquired |

**Returns:** [*SemaphoreLock*](../wiki/Class:%20SemaphoreLock)

Defined in: [src/semaphoreLock.ts:20](https://github.com/havelessbemore/semafy/blob/fa57329/src/semaphoreLock.ts#L20)

## Properties

### isAcquired

• `Protected` **isAcquired**: *boolean*

Whether or not the semaphore is acquired

Defined in: [src/semaphoreLock.ts:16](https://github.com/havelessbemore/semafy/blob/fa57329/src/semaphoreLock.ts#L16)

___

### semaphore

• `Protected` **semaphore**: [*RawSemaphore*](../wiki/Class:%20RawSemaphore)

The semaphore being locked

Defined in: [src/semaphoreLock.ts:20](https://github.com/havelessbemore/semafy/blob/fa57329/src/semaphoreLock.ts#L20)

## Methods

### isLocked

▸ **isLocked**(): *boolean*

Check if locked

**Returns:** *boolean*

Defined in: [src/semaphoreLock.ts:35](https://github.com/havelessbemore/semafy/blob/fa57329/src/semaphoreLock.ts#L35)

___

### unlock

▸ **unlock**(): *void*

If locked, then unlock

**Returns:** *void*

Defined in: [src/semaphoreLock.ts:42](https://github.com/havelessbemore/semafy/blob/fa57329/src/semaphoreLock.ts#L42)
