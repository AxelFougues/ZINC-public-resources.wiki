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
         "globalAmplitudeEffect":0,
         "sineAmplitudeEffect":0,
         "sineFrequencyEffect":0,
         "squareAmplitudeEffect":0,
         "squareFrequencyEffect":0,
         "sawAmplitudeEffect":0,
         "sawFrequencyEffect":0,
         "ampModFrequencyEffect":0,
         "freqModfrequencyEffect":0,
         "freqModIntensityEffect":0,
         "isFailure":false,
         "isSuccess":false,
         "triggerIsMax":true,
         "needsEvaluation":false
      },
      {
         "directional":false,
         "globalAmplitudeEffect":0,
         "sineAmplitudeEffect":0,
         "sineFrequencyEffect":0,
         "squareAmplitudeEffect":0,
         "squareFrequencyEffect":0,
         "sawAmplitudeEffect":0,
         "sawFrequencyEffect":0,
         "ampModFrequencyEffect":0,
         "freqModfrequencyEffect":0,
         "freqModIntensityEffect":0
         "isFailure":false,
         "isSuccess":false,
         "triggerIsMax":true,
         "needsEvaluation":false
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
         "freqModIntensityEffect":0
         "isFailure":false,
         "isSuccess":false,
         "triggerIsMax":true,
         "needsEvaluation":false
      },
      {
         "directional":false,
         "globalAmplitudeEffect":0,
         "sineAmplitudeEffect":0,
         "sineFrequencyEffect":0,
         "squareAmplitudeEffect":0,
         "squareFrequencyEffect":0,
         "sawAmplitudeEffect":0,
         "sawFrequencyEffect":0,
         "ampModFrequencyEffect":0,
         "freqModfrequencyEffect":0,
         "freqModIntensityEffect":0
         "isFailure":false,
         "isSuccess":false,
         "triggerIsMax":true,
         "needsEvaluation":false
      }
   ],
   "baseSignal":{
      "globalAmplitude":0.0,
      "sineAmplitude":1.0,
      "sineFrequency":200.0,
      "squareAmplitude":0.0,
      "squareFrequency":0.0,
      "sawAmplitude":0.0,
      "sawFrequency":0.0,
      "ampModFrequency":0.0,
      "freqModFrequency":0.0,
      "freqModAmplitude":0.0
   }
}
```

 - `properties`: The sets of properties for Red, Green, Blue and Alpha layers in that order.
     - `directional`: Should the layer be sampled using directionality or simply by value, see [Bubble Worlds](https://github.com/AxelFougues/ZINC-public-resources/wiki/Bubble-Worlds) page.
     - `[X]Effect`: The type of effect function that will be applied to the X parameter by the layer sample, see [Bubble Worlds](https://github.com/AxelFougues/ZINC-public-resources/wiki/Bubble-Worlds) page.
    - `isFailure`: Should this layer trigger a failure when conditions are met.
    - `isSuccess`: Should this layer trigger a success when conditions are met.
    - `triggerIsMax`: If true a maximum value sample will trigger a success/failure. Otherwise a minimum value sample will trigger a success/failure.
    - `needsEvaluation`: Enables trigger evaluation for this layer. Should be set to `isFailure OR isSuccess`.
- `baseSignal`: The default parameters the output should hold while not being effected.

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

Recommended frequency values are between 50 and 500 Hz while amplitudes are always normalized (0.0 to 1.0);