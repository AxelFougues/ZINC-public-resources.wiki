# 🔎About the feature
This is where you manage your upgrades! You can create a list of your upgrades and fill in some details about each. 

Having your implants listed in my upgrades will allow you to use them in the features throughout the app!

My Upgrades also features a 3D visualiser that shows your upgrades on a virtual body.

# 🕹Tutorial
## Adding your upgrades
- Tap the "+" button to add an upgrade and select the corresponding product. If your product is not standard and listed there then head to the [Products](https://github.com/AxelFougues/ZINC-public-resources/wiki/Products) feature where you can expand the list with your own custom ones.

- You can now see your upgrade in the list. It has a default name. Tap it to open it and tap "Edit Upgrade". Here you can modify all the information about it by just tapping on the fields.

- Done? Great! Now close the editor with "X". You are back to the list and your upgrade is there. Added upgrades with a valid location will be visible in the 3D visualiser (floating button next to the Add Upgrade one).

# 🛠Technical information
## User upgrades
The user upgrades list is saved localy under `UserData/Upgrades`, see [Local Files](https://github.com/AxelFougues/ZINC-public-resources/wiki/Local-Files).
Each upgrade has a unique identifier composed of the Android device's unique identifier with and incremental integer appended to it.
This identifier is used to associate other saved files such as tests results to the implant.
If an upgrade is deleted, associated files will remain. 
⚠️It is possible that a subsequently created implant obtains the same id as a deleted one in which case it might display preexisting files with the same id. This will be fixed.


