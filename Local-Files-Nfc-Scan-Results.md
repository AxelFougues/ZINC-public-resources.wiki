
## 🗃 NFC Scan Results
### File naming and location
NFC scan results share a common file structure with [NDEF scan results](https://github.com/AxelFougues/ZINC-public-resources/wiki/Local-Files#-ndef-scan-results). They are saved and processed in `NFCResults\`.
The naming of the scan result files follows this pattern:

`[NFCScan|NDEFScan]-[year]_[month]_[day]_[upgradeID|tagUID].JSON`

While the types and the date are purely indicative, the name must contain the upgrade id to be properly processed by ZINC.

### File structure example
```json
{
   "time":"2023_07_13_14_27",
   "tag":{
      "ID":"0429A6D2CD5280",
      "atqa":[
         68,
         0
      ],
      "sak":0,
      "technologies":[
         6,
         3,
         4
      ],
      "manufacturer":"04",
      "scanDuration":2734,
      "versionData":"0004040502021503",
      "writable":false,
      "storageSize":1912,
      "ndefMessage":{
         "Success":true,
         "Error":0,
         "records":[
            {
               "type":2,
               "payload":[
                  99,
                  ...
                  108
               ],
               "uri":"vnd.android.nfc://ext/android.com:pkg",
               "text":"",
               "languageCode":"",
               "textEncoding":0,
               "mimeType":"",
               "mimeData":[
                  
               ]
            }
         ]
      },
      "rawContents":[
         {
            "sector":0,
            "content":[
               {
                  "blockIndex":0,
                  "blockContent":[
                     4,
                     41,
                     166,
                     210
                  ],
                  "byteTypes":[
                     3,
                     3,
                     3,
                     3
                  ],
                  "writable":true,
                  "readable":true,
                  "locked":false,
                  "blocked":false
               },
                 ...
               {
                  "blockIndex":255,
                  "blockContent":[
                     0,
                     0,
                     0,
                     0
                  ],
                  "byteTypes":[
                     0,
                     0,
                     0,
                     0
                  ],
                  "writable":false,
                  "readable":false,
                  "locked":true,
                  "blocked":true
               }
            ]
         }
      ],
      "icName":"NTAG I2C plus 2k"
   },
   "userUpgradeID":""
}
```
- `time`: The time and date of the scan.
- `tag`: Information about the tag and its contents.
    - `ID`: The tag's UID.
    - `atqa`: The tag's ATQA (NFC scan only).
    - `sak`: The tag's SAK (NFC scan only).
    - `technologies`: A list of technology tags detected by Android.
    - `manufacturer`: The tag's standard NFC manufacturer id.
    - `scanDuration`: Total scan duration from TagTechnology.connect() to TagTechnology.close() in ms.
    - `versionData`: Used internally for chip identification (NFC scan only).
    - `writable`: Is the tag writable (not implemented) (NFC scan only).
    - `storageSize`: User available storage size in bytes (NFC scan only).
    - `ndefMessage`: NDEF contents and read results (NDEF scan only).
        - `Success`: Did the NDEF scan succeed.
        - `Error`: Optional error message from the NDEF read.
        - `records`: List of NDEF records detected on the tag.
            - See [NDEF records](https://github.com/AxelFougues/ZINC-public-resources/wiki/Local-Files#-ndef-records)
    - `rawContent`: Raw tag memory content, a list of sectors (NFC scan only).
        - `sector`: Sector index.
        - `content`: List of block within the sector.
            - `blockIndex`: Block's index within the sector.
            - `blockContent`: Block's byte content. Represented in Integers for serialization purposes.
            - `byteTypes`: Block's bytes semantic representation. See [Block Colorization Scheme semantics](https://github.com/AxelFougues/ZINC-public-resources/wiki/Local-Files#block-colorization-scheme-semantics)
            - `writable`: Is the block writable.
            - `readable`: Is the block readable.
            - `locked`: Is the block locked.
            - `blocked`: Is the block blocked.
    - `icName`: Name of the chip if identified. Coresponds to internal IC database's readableName field (NFC scan only).
- `userUpgradeID`: The associated user upgrade ID if any.

**Technology tags**
```csharp
public enum NFCTechnology {
        UNKNOWN,
        ISO_DEP,
        MIFARE_CLASSIC,
        MIFARE_ULTRALIGHT,
        NDEF,
        NDEF_FORMATABLE,
        NFC_A,
        NFC_B,
        NFC_BARCODE,
        NFC_F,
        NFC_V
    }
```

**NDEF Read Error**
```csharp
public enum NDEFReadError { 
    NONE, 
    HAS_UNREADABLE_RECORDS, 
    UNKNOWN, 
    USER_CANCEL, 
    TIMEOUT, 
    NO_RECORDS 
}
```
