## ☝️Haptic Test Results
### File naming and location

The naming of the test result files follows this pattern:

`HapticTestResults\[upgradeID]\[Test_Type]_[WaveType]\[year]_[month]_[day]_[hours]_[seconds]([optional id]).JSON`

Each file represents a single question (see Haptic Analytics.

⚠️The file structure must be respected for ZINC to recognize the files properly.

### File structure example

```json
{
   "testType":1,
   "waveType":2,
   "userUpgrade":{
      "id":"17a3a4b3d3bf0847600d8f4434bz7dd531f5c63e0",
      "readableName":"Juniper",
      "product":"Sense52",
      "locationIndex":12,
      "installDate":"06/10/2004"
   },
   "device":1,
   "testFrequencies":[
      50.0,
      275.0,
      50.0
   ],
   "testAmplitudes":[
      1.0,
      1.0,
      1.0
   ],
   "testOffsets":[
      0.17000000178813935,
      0.30000000298023225,
      0.15999999523162843
   ],
   "testResponses":[
      "B",
      "B",
      "same"
   ],
   "testTruths":[
      "B",
      "B",
      "B"
   ]
}
```

 - `testType`: Type of test that was done.
 - `waveType`: Type of wave used for this test.
 - `userUpgrade`: The biomagnet being tested.
 - `device`: The lodestone or stimulation device used. 
 - `testFrequencies`: Frequency values tested, in order, for test types where applicable.
 - `testAmplitudes`: Amplitude values tested, in order, for test types where applicable.
 - `testOffsets`: Offset values tested, in order, for test types where applicable.
 - `testResponses`: User responses, in order.
 - `testTruths`: Correct responses, for test types where applicable.

**Possible responses**

`"yes","no","a","b","same"`

**Response sets**

```
YN: yes,no
AB: a,b
ASB: a,same,b
```

**Test types**

```csharp
enum HapticTestType { 
   Amplitude_Detection, //YN
   Amplitude_Discrimination, //ASB
   Frequency_Discrimination, //tbd
   Temporal_Discrimination //tbd
}
```

**Wave types**

```csharp
enum TestWaveType { 
   Sine, 
   Square, 
   Saw 
};
```

**Device types**

```csharp
enum LodestoneType { 
   DIY, 
   PICO 
}
```
