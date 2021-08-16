## CustomNamer
CustomNamer lets a user provide an input for 1 string for Standard Pokemon (PK3+) and 1 string for Gameboy Pokemon (PK1 and PK2) for naming customization. This page will be divided into sections regarding using Properties, Numerical Formatting, Nested Properties, Enums, Custom Extensions. Some cursory knowledge regarding the PKHeX source code may be needed to make use of CustomNamer to its full extent.

### Using PKM Properties
- PKM properties are all the details regarding the PKM file that are not functions (Methods). In the PKHeX sourcecode, you will see these properties being called like this `pkm.<PropertyName>`
- Examples of PKM properties would be as follows:
  - `PID` : Outputs a 32 bit integer that represents the PID of the Pokemon.
  - `EncryptionConstant` : Outputs a 32 bit integer that represents the EC of the Pokemon.
  - `OT_Name` : Outputs the name of the Original Trainer of the Pokemon.
  - `IV_HP` : Outputs an integer representing the HP IV of the Pokemon.
- You can look up some more examples of these properties in the [PKM.cs file](https://github.com/kwsch/PKHeX/blob/master/PKHeX.Core/PKM/PKM.cs#L49-L136)
- The CustomNamer is able to pull data from these properties as long as the property is enclosed in curly braces {}
- For example, the following CustomNamer string: `{Species} - {OT_Name}.{OT_Gender} - {Nickname} - {PID}` will give the following result: `807 - Fula City.0 - Zeraora - 2970338527.pk8` for [this mon](https://imgur.com/a/n4gYYzd)
  - `Species` is an integer and pk.Species will give the integer dex number of the species (807) for Zeraora
  - `OT_Name` is the name of the OT which is "Fula City" in this case
  - `OT_Gender` is another integer where the Male gender is 0 and Female gender is 1
  - `Nickname` is the Nickname of the Pokemon. Since it does not have a nickname, it retains the species name ("Zeraora")
  - `PID` is a 32 bit integer. `B10BC4DF` in hexadecimal is equal to 2970338527

