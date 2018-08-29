We provide support for publishing custom events to a custom Azure Event Grid Topics.

Import the following namespace into your project:
```csharp
using Arcus.EventGrid.Publishing;
```

Next, create an `EventGridPublisher` instance via the `EventGridPublisherBuilder` which requires the endpoint & authentication key of your custom topic endpoint.
```csharp
var eventGridPublisher = EventGridPublisher
                           .ForTopic(topicEndpoint)
                           .UsingAuthenticationKey(endpointKey)
                           .Build();
```

Create your event payload and publish it
```csharp
string eventSubject = "/cars/1-TOM-337";
string eventType = "Arcus.Docs.NewCarRegistered";
string eventId = Guid.NewGuid().ToString();
var events = new List<NewCarRegisteredEvent>
{
    new NewCarRegisteredEvent(licensePlate)
};

await eventGridPublisher.Publish(eventSubject, eventType, events, eventId);
```