This document presents the actions available for interacting with the messaging system.

## Types
- Message: Redis used as provider, for pub and sub
- Events: Using the Node:Events provider itself

## Methods: 
```typescript
  ping: () => Promise<string>
  sub(topic: string, callback: (snapshot: any, topic?: string) => Promise<void>): Promise<void>
  pub(topic: string, value: any): Promise<void | number>
```

### Ping the messaging. `ping`
The ping function is commonly used in cache systems to verify if the cache service is available and responding correctly.
When an application relies on the cache to store and retrieve data, it's essential to ensure the cache service is operational. The ping function allows the application to send a simple request to the cache service and receive a response back. If the response is successfully received, the application can infer that the cache service is functioning correctly.

Returns: A Promise resolving to a ping result string.

```typescript
import queues from '@infrastructure/queues/actions';

cache.ping()
  .then((result) => console.log('Ping result:', result))
  .catch((error) => console.error('Error:', error));
```

### Publish a message. `pub`
The pub function facilitates the publication of a value to a specified topic. The pub function serves to transmit data effectively within a designated topic.

Parameters:

- `topic`: topic (or subject) for which you want to publish some value.
- `vals`: the amount to be published and sent to the corresponding topic.

Returns: A Promise resolving to a confirmation number or null on error.

```typescript
import cache from '@infrastructure/queues/actions';

queues.pub('topic', { keyname : 'content' })
.then((result) => console.log('result:', result))
.catch((error) => console.error('Error:', error));

```

### Subscribing to a specific topic. `sub`
The sub function operates as an asynchronous mechanism enabling subscription to a designated topic. It serves as a means to receive updates or notifications within a particular subject area, allowing for dynamic engagement with relevant data streams.


Parameters:
- `topic`: This parameter specifies the topic to which you want to subscribe. It's a string representing the topic of interest where you want to receive updates or notifications.

- `callback`: This parameter is a function that will be invoked whenever there's an update or change in the subscribed topic. The function takes two parameters: snapshot, which represents the current state or snapshot of the topic, and topic (optional), which is the topic itself. The callback function is responsible for handling the updates received from the subscribed topic.


```typescript
import cache from '@infrastructure/queues/actions';

queues.sub('topic', async (snap) => Logs.console.info(snap) )
.catch((error) => console.error('Error:', error));

```
