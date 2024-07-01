content. Represented in Integers for serialization purposes.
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
