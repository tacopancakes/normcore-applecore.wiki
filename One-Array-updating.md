
Normchore does not allow changing out the model array. Nor does changing values in it produce an option for a didChange event.
+ It dooes have a modelAdded() event but to store arrays youll have to 
+ create a root array, then a data array and then indivisual models for each item in the data array.
+ Then put the modelAdded event on the root array.
+ Then time someone else reads the modelAdded event thell have to read the latest array item on the stack and update thier data


Using one RealtimeArray to store some values.
However you do not get an didChange event

```
MultiColorsModel m1 = new MultiColorsModel();
MultiColorsModel m2 = new MultiColorsModel();
m1.color = Color.green;
m2.color = Color.yellow;

model.multiColors.Add( m1 );
model.multiColors.Add( m2 );

// later on
model.multiColors[0].color = Color.blue;
model.multiColors[1].color = Color.cyan;
```