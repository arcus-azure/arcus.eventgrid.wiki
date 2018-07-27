We provide support for deserializing events to typed objects:
```csharp
var eventGridMessage = EventGridMessage<BlobEventData>.Parse(rawEvent)
```

Currently we provide support for the following events:
- **Azure Storage** ([docs](https://docs.microsoft.com/en-us/azure/event-grid/event-schema-blob-storage))
   - `Microsoft.Storage.BlobCreated`
- **Azure Event Hubs** ([docs](https://docs.microsoft.com/en-us/azure/event-grid/event-schema-event-hubs))
   - `Microsoft.EventHub.CaptureFileCreated`
- **Azure IoT Hub** ([docs](https://docs.microsoft.com/en-us/azure/event-grid/event-schema-iot-hub))
   - `Microsoft.Devices.DeviceCreated`
   - `Microsoft.Devices.DeviceDeleted`