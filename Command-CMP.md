Used to compare the loaded variable.

## Example
```
LDA ~3					// Loads memory address 3
CMP #0x65 				// Compares it to the hex value 0x65
BRZ Linear_Preset 			// If the comparison is true - jump to this label
```
### Related
[BRZ](Command-BRZ) | [LDA](Command-LDA)