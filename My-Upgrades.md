# 🔎About the feature
This is where you manage, test, and study your upgrades! You can create a list of your upgrades and fill in some details about each. Having your implants listed in my upgrades will allow you to test them (magnets) and explore the results with nicely organized analytics!

# 🕹Tutorial
## Adding your upgrades
- Tap the "+" button to add an upgrade and select the corresponding product. If your product is not standard and listed there see you in the [Products](https://github.com/AxelFougues/ZINC-public-resources/wiki/Products)feature where you can expand the list with your own custom ones.

- You can now see your upgrade in the list. It has a default name. Tap it to open it and tap "Edit Upgrade". Here you can modify all the information about it by just tapping on the fields.

- Done? Great! Now close the editor with "X". You are back to the list and your upgrade is there.

## Testing your magnets
- For magnetic implants, you will see a magnifying glass button. You can tap that to proceed to the tests. There you will have to choose what test you want to perform and how much time you have (the longer the better the results). You can also select a wave type (sine, square, saw), if you're confused leave it to the default or go to the [Haptic Lab](https://github.com/AxelFougues/ZINC-public-resources/wiki/Haptic-Lab) and play around for a bit.
Then follow the instructions attentively! Always reply truthfully, it's science, not a school exam!

- When results are available a second button will be available. It will take you to the results dashboard. There you can toggle between visualizations and see a list of all your results. By default, all the results are used but you can select some of your results from the file list and tap the file with a magnifying glass icon to process just those.

# 🛠Technical information
## User upgrades
The user upgrades list is saved localy under `UserData/Upgrades`.
Each upgrade has a unique identifier composed of the Android device's unique identifier with and incremental integer appended to it.
This identifier is used to associate other saved files such as tests results to the implant.
If an upgrade is deleted, associated files will remain. 
⚠️It is possible that a subsequently created implant obtains the same id as a deleted one in which case it might display preexisting files with the same id. This will be fixed.
#### User Upgrade anatomy:
```
//Upgrade data
 - id: unique identifier
 - readableName: a textual name modifiable by the user
 - product: the [product](https://github.com/AxelFougues/ZINC-public-resources/wiki/Products) associated with this upgrade, chosen by the user
 - location: where the upgrade is located on the user, set by the user
 - installDate: date of installation set by the user
 
```

## Haptic tests
Tests are done in "sequences":
Each test type can be either skipped or done in one of the three levels (short, standard, long).
Levels will define the granularity of the test. In other words the number of individual questions.
The user also selects the wave type to be used in this sequence (sine, square, saw).
The user is instructed with the test requirements and guidelines:

```
BEFORE YOU START
- Plug in your Lodestone
- Make sure your device's volume is all the way up
- Place your device down and get comfortable with your implant as close to the stimulator as possible without touching it.
- Regular breaks are strongly recommended.
For the test results to be reliable and optionally be shared please make sure you are NOT:
- Within two week of implantation
- In an uncomfortable ambient temperature, too cold or too hot
- Under the influence of any substance at any level. Including coffee, alcohol, drugs and strong medicine
- Severely sick or injured, especially in the tested area
- Under extreme tiredness, stress, pregnancy or other sense altering states
Test results will be saved and visible locally. They can be exported and can optionally be shared to a public database for science.
```
All tests are composed of a series of questions. A break can be taken in between each question and is recommended at regular intervals.
For each question:
- Wait for user to tap a "Ready" button
- Render the haptic signal
- Show the question and answer buttons. 
- Wait for the user's choice.

Results are saved independently for each test type even when performed in a sequence.

### Amplitude discrimination
A list of equally spaced amplitude values (number based on the user-selected granularity) is selected from the testable range.

A list of equally spaced frequency values (number based on the user-selected granularity) is selected from the testable range.

Each frequency-amplitude pair is presented in random order as follows:
`[0.5s no signal] [1s signal] [0.5s no signal]`

Then the user is presented with the question:
```
"Did you feel any stimulation?"
0 - "No"
1 - "Yes"
```
### Amplitude discrimination
A list of equally spaced frequency values (number based on the user-selected granularity) is selected from the testable range.

A list of offsets (number based on the user-selected granularity) is selected from the testable range.

A fixed amplitude value (`MAX_AMPLITUDE - (MAX_OFFSET / 2)`) is selected.

Each frequency-offset pair will be tested in random order.

The test values are presented in random order as follows:

`[0.5s no signal] [1s amplitude + offset / 2] [1s no signal] [1s amplitude - offset / 2] [0.5s no signal]`

or

`[0.5s no signal] [1s amplitude - offset / 2] [1s no signal] [1s amplitude + offset / 2] [0.5s no signal]`

Then the user is presented with the question:
```
"Which stimulation was stronger?"
0 - "First"
1 - "Same"
2 - "Second"
```

### Frequency discrimination
_In development._

### Temporal discrimination
_In development._

## Haptic Test Results
- Latest mode: Will display the latest result for each test and each wave type if available.

- Average mode: Will average data per test and wave type from all results.

- Optimized mode: _In development._

- Custom selection will limit the processed results to the selected ones.

- Wave type toggles will limit the processed results to the selected types.

#### Result file anatomy:
```
//Test data
 - time: time and date when the test was saved
 - testType: type of test(Amplitude_Detection, Amplitude_Discrimination, Frequency_Discrimination, Temporal_Discrimination)
 - waveType: wave used for this test (Sine, Square, Saw)

//User data
 - userUpgrade: information about the tested bio-magnet
 - device: haptic stimulation device used for the test (DIY, PICO)

//Test data lists
 - testFrequencies: frequency values per question in order, when applicable
 - testAmplitudes: amplitude values per question in order, when applicable
 - testOffsets: offset values per question in order, when applicable
 - testResponses: user answer per question in order
 - testTruths: correct answer per question in order, when applicable
```

## References
- [Axel Fougues - Subdermal Magnetic Implants RnD](https://github.com/AxelFougues/Subdermal-Magnetic-Implants-RnD)

- [Harrison, I.](https://centaur.reading.ac.uk/view/creators/90006780.html) (2015) [Sensory enhancement, a pilot perceptual study of subdermal magnetic implants.](https://centaur.reading.ac.uk/40664/) PhD thesis, University of Reading.

-  Ian Harrison, Kevin Warwick & Virginie Ruiz (2018) [Subdermal Magnetic Implants: An Experimental Study, Cybernetics and Systems](https://www.tandfonline.com/doi/abs/10.1080/01969722.2018.1448223)

- [SciHub](https://sci-hub.ru/)