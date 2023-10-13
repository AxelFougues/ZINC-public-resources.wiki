# 🔎About the feature

When presented with a compatible NFC tag, Power Scan will connect and continuously communicate with it until the tag becomes out of reach. This keeps the phone's NFC field on continuously, providing maximum power to the tag and anything around it. Usually, this is used with tags with LEDs to keep the LED lit continuously.

### xLEDs and field detectors
Some NFC LEDs like the xLED do not have an NFC chip onboard that Android is able to detect. Currently, these are not supported fully (will blink). We are actively looking for a solution to that, but it is mostly reliant on how much control the Android API gives us over the NFC hardware.

# 🕹Tutorial
- Open up Power Scan. It says "Scanning".

- Approach your LED-equipped tag to read it. Once it says "Powering", connection has been established.

- Keep the tag within read distance and the LED should stay powered.

- When you remove the tag, connection will be lost and you can start over.

# 🛠Technical information
## Chip Support
 - 🟥: No support
 - 🔜: Under development
 - ☑️: Untested
 - ✅: Tested 

### Support
 - 🟥 Mo chip (xLED)
 - ✅ NFC A 
    - ☑️ Mifare Classic
    - ✅ Mifare Ultralight (xSIID)
 - 🔜 NFC B
 - 🔜 NFC F
 - 🔜 NFC V
