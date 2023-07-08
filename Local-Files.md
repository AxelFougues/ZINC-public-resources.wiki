# 📑Files
ZINC local files can be found at `/storage/emulated/<userid>/Android/data/com.AzApps.ZINC/files` on most devices (some older phones might point to a location on the SD card if present). Some Android file explorers might hide these folders to protect your feelings or something. Try another file explorer app or use your PC.

- [🛍Custom Products](https://github.com/AxelFougues/ZINC-public-resources/wiki/Local-Files#custom-products)
- [💉User Upgrades](https://github.com/AxelFougues/ZINC-public-resources/wiki/Local-Files#user-upgrades)
- [☝️Haptic Test Results](https://github.com/AxelFougues/ZINC-public-resources/wiki/Local-Files#haptic-test-results)
- [🔮Bubble Worlds](https://github.com/AxelFougues/ZINC-public-resources/wiki/Local-Files#bubble-worlds)
- [🎨Theme](https://github.com/AxelFougues/ZINC-public-resources/wiki/Local-Files#theme)
- [📫Remote](https://github.com/AxelFougues/ZINC-public-resources/wiki/Local-Files#remote)

## 🔔Feed Subscriptions
### File naming and location
Sources for the feed as well as the filters for those sources are fully customizable. Just modify the file at `UserData\FeedSubscriptions.JSON`.

### File structure example
```json
{
   "subscriptions":[
      {
         "rssUrl":"https://forum.dangerousthings.com/latest.rss",
         "categoryFilters":[
            "Projects",
            "Dangerous Announcements",
            "DT Info",
            "Community Projects"
         ],
         "brands":[
            "Dangerous Things"
         ]
      },
      {
         "rssUrl":"https://forum.biohack.me/index.php?p=/discussions/feed.rss",
         "categoryFilters":[
            "Announcements",
            "Magnets",
            "RFID/NFC",
            "Coatings, transdermals, other implants",
            "Prosthetics, wearables, and haptics"
         ],
         "brands":[
            "Biohack.me"
         ]
      },
      {
         "rssUrl":"https://walletmor.com/blogs/news.atom",
         "categoryFilters":[
         ],
         "brands":[
            "Walletmor"
         ]
      }
   ]
}
```

 - `rssUrl`: The RSS or Atom feed url of the source
 - `categoryFilters`: These filters will apply on the category field of the items coming from said source
 - `brands`: A list of references to the `readableName` field of the internal brand database. Used to decorate feed items with icons representing the source.

## 🛍Custom Products
### File naming and location
Custom products are listed in a unique file `UserData\CustomProducts.JSON`.

### File structure example
```json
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
```csharp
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
```json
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

```csharp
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

## 🔮Bubble Worlds
### File naming and location
Custom Bubble world maps can be placed in `BubbleWorlds\`.
The file name will be used as a display name in ZINC.

To learn how to make your own maps go to the [Bubble Worlds](https://github.com/AxelFougues/ZINC-public-resources/wiki/Bubble-Worlds) page.

### File structure example

**Custom layer properties example file**

```json
{
   "properties":[
      {
         "directional":false,
         "globalAmplitudeEffect":1,
         "sineAmplitudeEffect":0,
         "sineFrequencyEffect":0,
         "squareAmplitudeEffect":0,
         "squareFrequencyEffect":0,
         "sawAmplitudeEffect":0,
         "sawFrequencyEffect":0,
         "ampModFrequencyEffect":0,
         "freqModfrequencyEffect":0,
         "freqModIntensityEffect":0,
         "baseGlobalAmplitude":0.0,
         "baseSineAmplitude":1.0,
         "baseSineFrequency":200.0,
         "baseSquareAmplitude":0.0,
         "baseSquareFrequency":0.0,
         "baseSawAmplitude":0.0,
         "baseSawFrequency":0.0,
         "baseAmpModFrequency":0.0,
         "baseFreqModfrequency":0.0,
         "baseFreqModIntensity":0.0
      },
      {
         "directional":false,
         "globalAmplitudeEffect":1,
         "sineAmplitudeEffect":0,
         "sineFrequencyEffect":0,
         "squareAmplitudeEffect":0,
         "squareFrequencyEffect":0,
         "sawAmplitudeEffect":0,
         "sawFrequencyEffect":0,
         "ampModFrequencyEffect":0,
         "freqModfrequencyEffect":0,
         "freqModIntensityEffect":0,
         "baseGlobalAmplitude":0.0,
         "baseSineAmplitude":1.0,
         "baseSineFrequency":200.0,
         "baseSquareAmplitude":0.0,
         "baseSquareFrequency":0.0,
         "baseSawAmplitude":0.0,
         "baseSawFrequency":0.0,
         "baseAmpModFrequency":0.0,
         "baseFreqModfrequency":0.0,
         "baseFreqModIntensity":0.0
      },
      {
         "directional":false,
         "globalAmplitudeEffect":1,
         "sineAmplitudeEffect":0,
         "sineFrequencyEffect":0,
         "squareAmplitudeEffect":0,
         "squareFrequencyEffect":0,
         "sawAmplitudeEffect":0,
         "sawFrequencyEffect":0,
         "ampModFrequencyEffect":0,
         "freqModfrequencyEffect":0,
         "freqModIntensityEffect":0,
         "baseGlobalAmplitude":0.0,
         "baseSineAmplitude":1.0,
         "baseSineFrequency":200.0,
         "baseSquareAmplitude":0.0,
         "baseSquareFrequency":0.0,
         "baseSawAmplitude":0.0,
         "baseSawFrequency":0.0,
         "baseAmpModFrequency":0.0,
         "baseFreqModfrequency":0.0,
         "baseFreqModIntensity":0.0
      },
      {
         "directional":false,
         "globalAmplitudeEffect":1,
         "sineAmplitudeEffect":0,
         "sineFrequencyEffect":0,
         "squareAmplitudeEffect":0,
         "squareFrequencyEffect":0,
         "sawAmplitudeEffect":0,
         "sawFrequencyEffect":0,
         "ampModFrequencyEffect":0,
         "freqModfrequencyEffect":0,
         "freqModIntensityEffect":0,
         "baseGlobalAmplitude":0.0,
         "baseSineAmplitude":1.0,
         "baseSineFrequency":200.0,
         "baseSquareAmplitude":0.0,
         "baseSquareFrequency":0.0,
         "baseSawAmplitude":0.0,
         "baseSawFrequency":0.0,
         "baseAmpModFrequency":0.0,
         "baseFreqModfrequency":0.0,
         "baseFreqModIntensity":0.0
      }
   ]
}
```

 - `properties`: The sets of properties for Red, Green, Blue and Alph layers in that order.
 - `directional`: Should the layer be sampled using directionality or simply by value, see [Bubble Worlds](https://github.com/AxelFougues/ZINC-public-resources/wiki/Bubble-Worlds) page.
 - `[X]Effect`: The type of effect function that will be applied to the X parameter by the layer sample, see [Bubble Worlds](https://github.com/AxelFougues/ZINC-public-resources/wiki/Bubble-Worlds) page.
- `base[X]`: The default value X parameter should hold while not effected.

**Effect Types (Functions)**
```csharp
 public enum EffectType { 
   None, 
   Linear, 
   EaseOut, 
   EaseIn, 
   EaseInOut, 
   Step 
 }
```

## 🎨Theme
### File naming and location
A custom theme can be placed in `Theme\`.
The file (if formatted correctly) will automatically be used in ZINC instead of the default themes.
Naming: `*.JSON`

### File structure example
```json
{
   "background1":{
      "r":0.06666667014360428,
      "g":0.07058823853731156,
      "b":0.07450980693101883,
      "a":1.0
   },
   "background2":{
      "r":0.06666667014360428,
      "g":0.07058823853731156,
      "b":0.07450980693101883,
      "a":1.0
   },
   "backgroundAngle":-45,
   "panel1":{
      "r":1.0,
      "g":1.0,
      "b":1.0,
      "a":0.27843138575553896
   },
   "panel2":{
      "r":0.0,
      "g":0.0,
      "b":0.0,
      "a":0.0
   },
   "panelAngle":-45,
   "highlight1":{
      "r":0.05490197241306305,
      "g":0.8352941274642944,
      "b":0.6532025933265686,
      "a":1.0
   },
   "highlight2":{
      "r":0.0,
      "g":0.33452075719833376,
      "b":0.3400000035762787,
      "a":1.0
   },
   "highlightAngle":-45,
   "baseColor":{
      "r":1.0,
      "g":1.0,
      "b":1.0,
      "a":1.0
   },
   "accentColor":{
      "r":0.054901961237192157,
      "g":0.8352941274642944,
      "b":0.6549019813537598,
      "a":1.0
   },
   "halfTone":{
      "r":1.0,
      "g":1.0,
      "b":1.0,
      "a":0.2980392277240753
   }
}
```
 - `background`: Is a gradient from color 1 to color 2 with an angle of `backgroundAngle`. It mostly applies to large background surfaces.
 - `panel`: Is a gradient from color 1 to color 2 with an angle of `panelAngle`. It applies mostly to buttons and other medium-sized surfaces.
 - `highlight`: Is a gradient from color 1 to color 2 with an angle of `highlightAngle`. It applies mostly to outlines, icons, and accent elements.
 - `baseColor`: The default flat color. Mostly for text and icons.
 - `accent`: Similar to highlight but for text and some icons.
 - `halfTone`: A faded-out color for less intrusive text and de-selected or unavailable icons.

## 📫Remote 
Files in `Remote\` are extra content that has been synced from the web. For example, ZINC has an internal core database of products but if new products come out and ZINC is not easy to update then the new products can be added online and they will be pulled and merged automagically.

⚠️Avoid modifying the files here as you could break things.