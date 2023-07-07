# 📑File structure

## User Upgrades
### File naming and location
User Upgrades are listed in a unique file `UserData\MyUpgrades.JSON`.

### File structure example
```
{
   "savableUserUpgrades":[
      {
         "id":"17a3a4b3d3bf0847600d8f4434bb7dd531f5c63e0",
         "readableName":"Juniper",
         "product":"Titan",
         "locationIndex":12,
         "installDate":"03/07/2020"
      },
      {
         "id":"17a3a4b3d3bf0847600d8f4434bb7dd531f5c63e1",
         "readableName":"Hurricane",
         "product":"Apex Flex",
         "locationIndex":12,
         "installDate":"30/06/2023"
      }
   ]
}
```

## Haptic Test Results
### File naming and location

The naming of the test result files follows this pattern:
`HapticTestResults\[Test_Type]_[WaveType]_[year]_[month]_[day]_[upgraded].JSON`
While the types and the date are purely indicative, the name must contain the upgrade id to be properly processed by ZINC.

### File structure example
```
{
   "testType":1,
   "waveType":2,
   "userUpgrade":{ //See User Data Directory
      "id":"17a3a4b3d3bf0847600d8f4434bb7dd531f5c63e0",
      "readableName":"Juniper",
      "product":"Sense52",
      "locationIndex":12,
      "installDate":"06/10/2004"
   },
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
**Test types**
```
enum HapticTestType { 
   Amplitude_Detection, 
   Amplitude_Discrimination, 
   Frequency_Discrimination, 
   Temporal_Discrimination
}
```
**Wave types**
```
enum TestWaveType { 
   Sine, 
   Square, 
   Saw 
};
```