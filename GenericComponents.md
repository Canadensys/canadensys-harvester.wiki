-still in development in dev branch-

The harvester provide some generic implementations to allow developers to use their own domain object within the system.

## GenericAsyncProcessStep
GenericAsyncProcessStep a the most common step. It is also a simple message based implementation that allows you to received a specific object, process it into another object(or into the same object) and store the result.

## GenericAsyncStep
The GenericAsyncStep is a simple message based implementation that allows you to receive a specific objet and store it.

## GenericStreamStep
Used to stream specific object as messages (DefaultMessage).