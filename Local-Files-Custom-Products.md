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

