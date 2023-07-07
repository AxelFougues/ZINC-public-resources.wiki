# 📑File structure

## 🛍Custom Products
### File naming and location
Custom products are listed in a unique file `UserData\CustomProducts.JSON`.

### File structure example
```
{
   "customProducts":[
      {
         "readableName":"DoNext",
         "url":"https://forum.dangerousthings.com/t/the-donext-is-in/8037",
         "imageURL":"https://upload.wikimedia.org/wikipedia/commons/thumb/a/a5/Glazed-Donut.jpg/220px-Glazed-Donut.jpg",
         "isCustom":true,
         "xSizeMM":42.0,
         "ySizeMM":0.5,
         "zSizeMM":42.0,
         "typicalInfo":{
            "ID":"",
            "technologies":[
               
            ],
            "manufacturer":"",
            "scanDuration":0,
            "versionData":"",
            "writable":false,
            "storageSize":0,
            "ndefMessage":{
               "Success":false,
               "Error":0,
               "records":[
                  
               ]
            },
            "rawContents":[
               
            ],
            "icName":""
         },
         "typicalIC":"",
         "brands":[
            "Dangerous Things"
         ],
         "tags":14
      },
      {
         "readableName":"Kirby",
         "url":"https://en.wikipedia.org/wiki/Kirby_%28character%29",
         "imageURL":"https://upload.wikimedia.org/wikipedia/en/thumb/2/2d/SSU_Kirby_artwork.png/220px-SSU_Kirby_artwork.png",
         "isCustom":true,
         "xSizeMM":120.0,
         "ySizeMM":100.0,
         "zSizeMM":120.0,
         "typicalInfo":{
            "ID":"",
            "technologies":[
               
            ],
            "manufacturer":"",
            "scanDuration":0,
            "versionData":"",
            "writable":false,
            "storageSize":0,
            "ndefMessage":{
               "Success":false,
               "Error":0,
               "records":[
                  
               ]
            },
            "rawContents":[
               
            ],
            "icName":""
         },
         "typicalIC":"",
         "brands":[
            "Custom"
         ],
         "tags":40
      }
   ]
}
```
 - `readableName`: The literal product name, is and should remain unique.
 - `url`: A link to the product's web page.
 - `imageUrl`: A link to an online image of the product.
 - `isCustom`: Has this product been added by the user? Always true for custom products.
 - `xSizeMM`, ySizeMM, zSizeMM: Dimensions of the product in millimeters.
 - `typicalInfo`: The standard NFC chip information for products with the "HF" tag. Used mostly for product matching when scanning NFC tags.
 - `typicalIC`: References the `readableName `of an internal IC database. For products with the "HF" tag. Used mostly for product matching when scanning NFC tags.
 - `brands`: List of references to `readableName` of an internal Brands database.
 - `tags`: List of tags defining the product's capabilities. These are important since they are used to hide or enable options within other features such as haptic tests for magnets.

**Product Tags**
```
enum ProductTag {
    none = 0,
    LF = 1 << 0,
    HF = 1 << 1,
    led = 1 << 2,
    glow = 1 << 3,
    magnet = 1 << 4,
    sensor = 1 << 5,
    payment = 1 << 6

}
```




## 💉User Upgrades
### File naming and location
User Upgrades are listed in a unique file `UserData\MyUpgrades.JSON`.

### File structure example
```
{
   "savableUserUpgrades":[
      {
         "id":"17a3a4b3d3bf0847600d8f4434bz7dd531f5c63e0",
         "readableName":"Juniper",
         "product":"Titan",
         "locationIndex":12,
         "installDate":"03/07/2020"
      },
      {
         "id":"17a3a4b3d3bf0847600d8f4434bz7dd531f5c63e1",
         "readableName":"Hurricane",
         "product":"Apex Flex",
         "locationIndex":12,
         "installDate":"30/06/2023"
      }
   ]
}
```

 - `id`: A unique identifier composed of the device's id and an incremental integer.
 - `readableName`: a literal name modifiable by the user.
 - `product`: the [product](https://github.com/AxelFougues/ZINC-public-resources/wiki/Products) associated with this upgrade, chosen by the user.
 - `location`: where the upgrade is located on the user, set by the user.
 - `installDate`: date of installation set by the user.

**Locations**

```
enum UpgradeLocation { 
   Thumb, 
   Index_finger, 
   Middle_finger, 
   Ring_finger, 
   Little_Finger, 
   Hand, 
   Wrist, 
   Arm, 
   Armpit, 
   Chest, 
   Ear, 
   Face, 
   Other 
}
```

## ☝️Haptic Test Results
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

```
enum HapticTestType { 
   Amplitude_Detection, //YN
   Amplitude_Discrimination, //ASB
   Frequency_Discrimination, //tbd
   Temporal_Discrimination //tbd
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

**Device types**

```
enum LodestoneType { 
   DIY, 
   PICO 
}
```

## 🔮Bubble Worlds
### File naming and location
Custom Bubble world maps can be placed in `BubbleWorlds\`.
The file name will be used as a display name in ZINC.

### File structure example
To learn how to make your own maps go to the [Bubble Worlds](https://github.com/AxelFougues/ZINC-public-resources/wiki/Bubble-Worlds) page.

## 📫Remote 
Files in `Remote\` are extra content that has been synced from the web. For example, ZINC has an internal core database of products but if new products come out and ZINC is not easy to update then the new products can be added online and they will be pulled and merged automagically.
⚠️Avoid modifying the files here as you could break things.