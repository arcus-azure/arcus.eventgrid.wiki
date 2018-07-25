Here is an example of how you can setup the `HybridConnectionHost` and receive query for events in your tests:
```csharp
[Trait(name: "Category", value: "Integration")]
public class EventPublishingTests : IAsyncLifetime
{
    private HybridConnectionHost _hybridConnectionHost;

    protected IConfiguration Configuration { get; }

    public async Task DisposeAsync()
    {
        await _hybridConnectionHost.Stop();
    }

    public async Task InitializeAsync()
    {
        var relayNamespace = "<azure-relay-namespace-name>";
        var hybridConnectionName = "<hybrid-connection-name>";
        var accessPolicyName = "<access-policy-name>";
        var accessPolicyKey = "<access-policy-key>";

        _hybridConnectionHost = await HybridConnectionHost.Start(relayNamespace, hybridConnectionName, accessPolicyName, accessPolicyKey);
    }

    [Fact]
    public async Task Publish_ValidParameters_Succeeds()
    {
        // Arrange
        var topicEndpoint = "<topic-endpoint>";
        var endpointKey = "<endpoint-key>";
        const string eventSubject = "integration-test";
        const string eventType = "integration-test-event";
        const string licensePlate = "1-TOM-337";
        var eventId = Guid.NewGuid().ToString();
        var events = new List<NewCarRegisteredEvent>
        {
            new NewCarRegisteredEvent(licensePlate)
        };

        // Act
        var eventGridPublisher = EventGridPublisher.Create(topicEndpoint, endpointKey);
        await eventGridPublisher.Publish(eventSubject, eventType, events, eventId);
        
        // Assert
        var receivedEvent = _hybridConnectionHost.GetReceivedEvent(eventId);
        Assert.NotEmpty(receivedEvent);
    }
}
```