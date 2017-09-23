Used with [CMP](Command-CMP) to jump to a label if the comparison is true.

Note: If not using CMP - use the command [JUMP](Command-JUMP)

## Example
```
LDA ~3					// Loads memory address 3
CMP #0x65 				// Compares it to the hex value 0x65
BRZ Linear_Preset 			// If the comparison is true - jump to this label
```
