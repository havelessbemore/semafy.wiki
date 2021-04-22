# Class: Mutex

A convenience class for defining a binary [Semaphore](../wiki/Class:%20Semaphore) (aka `new Semaphore(1);`).

Has the same methods as [Semaphore](../wiki/Class:%20Semaphore)

## Hierarchy

* [*Semaphore*](../wiki/Class:%20Semaphore)

  ↳ **Mutex**

## Constructors

### constructor

\+ **new Mutex**(): [*Mutex*](../wiki/Class:%20Mutex)

**Returns:** [*Mutex*](../wiki/Class:%20Mutex)

Overrides: [Semaphore](../wiki/Class:%20Semaphore)

Defined in: [src/mutex.ts:8](https://github.com/havelessbemore/semafy/blob/efc6b12/src/mutex.ts#L8)

## Properties

### semaphore

• `Protected` **semaphore**: [*RawSemaphore*](../wiki/Class:%20RawSemaphore)

The underlying raw semaphore

Inherited from: [Semaphore](../wiki/Class:%20Semaphore).[semaphore](../wiki/Class:%20Semaphore#semaphore)

Defined in: [src/semaphore.ts:19](https://github.com/havelessbemore/semafy/blob/efc6b12/src/semaphore.ts#L19)

## Accessors

### value

• get **value**(): *number*

The number of calls allowed to acquire the semaphore concurrently

**Returns:** *number*

Defined in: [src/semaphore.ts:63](https://github.com/havelessbemore/semafy/blob/efc6b12/src/semaphore.ts#L63)

## Methods

### clear

▸ **clear**(): *void*

Rejects all calls waiting for the semaphore. Rejected calls receive a [SemaphoreError](../wiki/Class:%20SemaphoreError)

**Returns:** *void*

Inherited from: [Semaphore](../wiki/Class:%20Semaphore)

Defined in: [src/semaphore.ts:44](https://github.com/havelessbemore/semafy/blob/efc6b12/src/semaphore.ts#L44)

___

### tryWait

▸ **tryWait**(): *undefined* \| [*SemaphoreLock*](../wiki/Class:%20SemaphoreLock)

Try to acquire the semaphore if immediately available.

**Returns:** *undefined* \| [*SemaphoreLock*](../wiki/Class:%20SemaphoreLock)

[SemaphoreLock](../wiki/Class:%20SemaphoreLock) and decrements the semaphore's [value](../wiki/Class:%20Mutex#value) if the semaphore could be acquired.
Otherwise, returns `undefined`

Inherited from: [Semaphore](../wiki/Class:%20Semaphore)

Defined in: [src/semaphore.ts:54](https://github.com/havelessbemore/semafy/blob/efc6b12/src/semaphore.ts#L54)

___

### wait

▸ **wait**(`callback?`: ``null``): *Promise*<[*SemaphoreLock*](../wiki/Class:%20SemaphoreLock)\>

Acquire (lock) the semaphore.

If the semaphore's [value](../wiki/Class:%20Mutex#value) is greater than zero, then the semaphore is acquired
and its [value](../wiki/Class:%20Mutex#value) is decremented. Otherwise, the call blocks until the semaphore
can be acquired or the call is rejected.

#### Parameters:

| Name | Type |
| :------ | :------ |
| `callback?` | ``null`` |

**Returns:** *Promise*<[*SemaphoreLock*](../wiki/Class:%20SemaphoreLock)\>

Inherited from: [Semaphore](../wiki/Class:%20Semaphore)

Defined in: [src/semaphore.ts:74](https://github.com/havelessbemore/semafy/blob/efc6b12/src/semaphore.ts#L74)

▸ **wait**(`callback`: [*SemaphoreCallback*](../wiki/Interface:%20SemaphoreCallback)): *void*

Acquire (lock) the semaphore.

If the semaphore's [value](../wiki/Class:%20Mutex#value) is greater than zero, then the semaphore is acquired
and its [value](../wiki/Class:%20Mutex#value) is decremented. Otherwise, the call blocks until the semaphore
can be acquired or the call is rejected.

#### Parameters:

| Name | Type | Description |
| :------ | :------ | :------ |
| `callback` | [*SemaphoreCallback*](../wiki/Interface:%20SemaphoreCallback) | A function to call once acquisition is successful or rejected |

**Returns:** *void*

Inherited from: [Semaphore](../wiki/Class:%20Semaphore)

Defined in: [src/semaphore.ts:84](https://github.com/havelessbemore/semafy/blob/efc6b12/src/semaphore.ts#L84)

___

### waitFor

▸ **waitFor**(`ms?`: ``null`` \| *number*, `callback?`: ``null``): *Promise*<[*SemaphoreLock*](../wiki/Class:%20SemaphoreLock)\>

Acquire (lock) the semaphore within a time limit.

It's the same as [wait()](../wiki/Class:%20Mutex#wait) except that there's a limit on the amount of time a call
can block to acquire the semaphore. If the timeout expires before the semaphore is
acquired, then the call is rejected.

#### Parameters:

| Name | Type | Description |
| :------ | :------ | :------ |
| `ms?` | ``null`` \| *number* | The maximum time (in milliseconds) to wait to acquire the semaphore. Defaults to 0 |
| `callback?` | ``null`` | - |

**Returns:** *Promise*<[*SemaphoreLock*](../wiki/Class:%20SemaphoreLock)\>

Inherited from: [Semaphore](../wiki/Class:%20Semaphore)

Defined in: [src/semaphore.ts:108](https://github.com/havelessbemore/semafy/blob/efc6b12/src/semaphore.ts#L108)

▸ **waitFor**(`ms`: *undefined* \| ``null`` \| *number*, `callback`: [*SemaphoreCallback*](../wiki/Interface:%20SemaphoreCallback)): *void*

Acquire (lock) the semaphore within a time limit.

It's the same as [wait()](../wiki/Class:%20Mutex#wait) except that there's a limit on the amount of time a call
can block to acquire the semaphore. If the timeout expires before the semaphore is
acquired, then the call is rejected.

#### Parameters:

| Name | Type | Description |
| :------ | :------ | :------ |
| `ms` | *undefined* \| ``null`` \| *number* | The maximum time (in milliseconds) to wait to acquire the semaphore. Defaults to 0 |
| `callback` | [*SemaphoreCallback*](../wiki/Interface:%20SemaphoreCallback) | A function to call once acquisition is successful or rejected |

**Returns:** *void*

Inherited from: [Semaphore](../wiki/Class:%20Semaphore)

Defined in: [src/semaphore.ts:119](https://github.com/havelessbemore/semafy/blob/efc6b12/src/semaphore.ts#L119)
