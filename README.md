# C# language protobuf for OpenFMB operational use cases

This repository contains the [C#](https://docs.microsoft.com/en-us/dotnet/csharp/) programming language Protocol Buffer (protobuf) definitions based on the OpenFMB operational use case data model located [here](https://gitlab.com/openfmb/data-models/ops).

## Including in your project

First, add an 'openfmb' folder inside of your project, and copy the OpenFMB C# Platform Specific *.cs files into it.

You'll also need to pull a couple of Nuget packages; an MQTT client like [MQTTNet](https://www.nuget.org/packages/MQTTnet/) and [Google Protocol Buffers](https://www.nuget.org/packages/Google.Protobuf/)
    

## Using

Add the following namespaces:

```c++
using Google.Protobuf;
using MQTTnet;
using MQTTnet.Client;
using MQTTnet.Client.Options;
using openfmb.commonmodule;
using openfmb.metermodule;
//TODO: other OpenFMB modules here as needed
```

Connecting to the MQTT Broker (using MQTTNet) and setting some event handlers via anonymous methods:

```c++
//Method to connect to MQTT broker and set event handlers
private async void mqttBrokerConnect(String brokerURL, int port)
{
    if (!isConnected)
    {
        var factory = new MqttFactory();
        this.mqttClient = factory.CreateMqttClient();
        var options = new MqttClientOptionsBuilder()
            .WithTcpServer(brokerURL, port)
            //.WithCredentials("foo", "bar")
            //.WithTls()
            .WithCleanSession()
            .Build();

        mqttClient.UseDisconnectedHandler(async e =>
        {
            writeMessage("DISCONNECTED FROM SERVER");
            await Task.Delay(TimeSpan.FromSeconds(5));

            try
            {
                await mqttClient.ConnectAsync(options);
            }
            catch
            {
                writeMessage("RECONNECTING FAILED!");
            }
        });

        mqttClient.UseConnectedHandler(e =>
        {
            writeMessage(String.Format("Connected to broker"));
        });
        mqttClient.UseDisconnectedHandler(e =>
        {
            writeMessage(String.Format("Disonnected from broker"));
        });

        mqttClient.UseApplicationMessageReceivedHandler(e =>
        {
            parseTopic(e.ApplicationMessage.Topic, e.ApplicationMessage.Payload);
        });

        await mqttClient.ConnectAsync(options);
    }
}

//Deserializing MQTT payload into an OpenFMB Profile instance
//Google's {ProfileClass}.Parser.ParseFrom() method handles object deserialization
private void parseTopic(String topic, byte[] payload)
{
    String[] topicSplit = topic.Split('/');
    String topicPrefix = (topicSplit.Length > 2) ? topicSplit[0] + "/" + topicSplit[1] : topic;

    switch (topicPrefix)
    {
        case @"openfmb/metermodule":
            MeterReadingProfile p = MeterReadingProfile.Parser.ParseFrom(payload);
           //TODO: do something with recieved and deserialized OpenFMB profile!
            break;

             //TODO: other OpenFMB topics

        default:
            return;
    } 
}

```

Publishing an OpenFMB profile:
Google ProtoBuf's IMessage.WriteTo() serliaizes the instance into a compressed byte array.

```c++
//Instantiate a MeterReadingProfile, populate the required fields, then add some random values
private void publishRandomMeterReadingProfile()
{
    Random rand = new Random();

    MeterReadingProfile profile = new MeterReadingProfile();
    profile.Meter = new Meter();
    profile.Meter.ConductingEquipment = new ConductingEquipment();
    profile.Meter.ConductingEquipment.NamedObject = new NamedObject();
    profile.Meter.ConductingEquipment.NamedObject.Name = "C121" + rand.Next(99999).ToString(); //meternumber
    profile.Meter.ConductingEquipment.MRID = Guid.NewGuid().ToString();
    profile.MeterReading = new MeterReading();
    profile.MeterReading.ConductingEquipmentTerminalReading = new ConductingEquipmentTerminalReading();
    profile.MeterReading.ConductingEquipmentTerminalReading.Terminal = new Terminal();
    profile.MeterReading.ConductingEquipmentTerminalReading.Terminal.Phases = new Optional_PhaseCodeKind();
            
    //Pick random phase
    Array vals = Enum.GetValues(typeof(PhaseCodeKind));
    profile.MeterReading.ConductingEquipmentTerminalReading.Terminal.Phases.Value = (PhaseCodeKind)vals.GetValue(rand.Next(vals.Length));

    //  PhaseMMTN 
    profile.MeterReading.PhaseMMTN = new PhaseMMTN();
    profile.MeterReading.PhaseMMTN.PhsA = new ReadingMMTN();
    profile.MeterReading.PhaseMMTN.PhsA.DmdWh = new BCR();
    //profile.MeterReading.PhaseMMTN.PhsA.DmdVAh
    //profile.MeterReading.PhaseMMTN.PhsA.DmdVArh
    profile.MeterReading.PhaseMMTN.PhsA.DmdWh.ActVal = (long)rand.Next(99999);
    profile.MeterReading.PhaseMMTN.PhsA.DmdWh.T = new Timestamp();
    profile.MeterReading.PhaseMMTN.PhsA.DmdWh.T.Seconds = (ulong)(DateTime.Now - new DateTime(1970, 1, 1)).TotalSeconds;
    //profile.MeterReading.PhaseMMTN.PhsA.DmdWh.Units.Value 
    //profile.MeterReading.PhaseMMTN.PhsA.DmdWh.Q.DetailQual
    //profile.MeterReading.PhaseMMTN.PhsA.SupVAh
    //profile.MeterReading.PhaseMMTN.PhsA.SupVArh
    //profile.MeterReading.PhaseMMTN.PhsA.SupWh
    //profile.MeterReading.PhaseMMTN.PhsA.TotVAh
    //profile.MeterReading.PhaseMMTN.PhsA.TotVArh
    //profile.MeterReading.PhaseMMTN.PhsA.TotWh.ActVal = 2000;

    //  ReadingMMTR 
    //TODO: ctors
    //profile.MeterReading.ReadingMMTR.DmdVAh
    //profile.MeterReading.ReadingMMTR.DmdVArh
    //profile.MeterReading.ReadingMMTR.DmdWh
    //profile.MeterReading.ReadingMMTR.LogicalNode 
    //profile.MeterReading.ReadingMMTR.SupVAh
    //profile.MeterReading.ReadingMMTR.SupVArh
    //profile.MeterReading.ReadingMMTR.SupWh

    //  ReadingMMXU
    //TODO: ctors
    //profile.MeterReading.ReadingMMXU.A.PhsA.....
    //profile.MeterReading.ReadingMMXU.W.Net
    //profile.MeterReading.ReadingMMXU.Hz.Mag.F = 60;
    //profile.MeterReading.ReadingMMXU.PF.PhsA.CVal.Mag.F
    //profile.MeterReading.ReadingMMXU.W.....

    this.publishOpenFMBProfile(profile);
}

/// <summary>
/// Encodes the profile object into a protobuf string, 
/// then publishes it to the topic "\openfmb\MeterReadingProfile\[MRID]"
/// </summary>
private void publishOpenFMBProfile(MeterReadingProfile profile)
{
    byte[] payload = null;

    using (var stream = new MemoryStream())
    {
        profile.WriteTo(stream);
        payload = stream.ToArray();
    }

    String topic = String.Format(@"openfmb/metermodule/MeterReadingProfile/{0}", profile.Meter.ConductingEquipment.MRID);
    publishMqttMessage(topic, payload);
}

private void publishMqttMessage(String topic, byte[] payload)
{
    var message = new MqttApplicationMessageBuilder()
        .WithTopic(topic)
        .WithPayload(payload)
        .Build();

    this.mqttClient.PublishAsync(message);
}
```


## Copyright

See the COPYRIGHT file for copyright information of information contained in this repository.

## License

Unless otherwise noted, all files in this repository are distributed under the Apache Version 2.0 license found in the LICENSE file.
