Load the accumulator.
Typically used to load a value or memory address for manipulation or comparison.

## Example
This example demonstrates calculating the preset code from an Opcode message. Dynalite has a very complex way of transmitting the preset number when it is not a Linear Preset.
```
//Extract Preset Number from Opcode
	LDA ~3					// Opcode
	CMP #0x65 				// Linear Preset 
	BRZ Linear_Preset
	CMP #0x00
	BRZ APPLY_BANK
	CMP #0x01
	BRZ APPLY_BANK
	CMP #0x02
	BRZ APPLY_BANK
	CMP #0x03
	BRZ APPLY_BANK
	CMP #0x0A
	BRZ ADJUST_OPCODE
	CMP #0x0B
	BRZ ADJUST_OPCODE
	CMP #0x0C
	BRZ ADJUST_OPCODE
	CMP #0x0D
	BRZ ADJUST_OPCODE
	NULL
Linear_Preset:					
	LDA ~2       			//Load preset code   
	BRA PresetNumber      
ADJUST_OPCODE:
	SUB #6      			//Adjust opcode
APPLY_BANK: 
	STA ~8
	LDA ~5
	LDX #8
	MUL
	ADD ~8
PresetNumber:
	INC              		 // preset number is 1 Based
	CMP 1
	BRZ PresetIs1
	CMP 2
	BRZ PresetIs2
	CMP 3
	BRZ PresetIs3
	CMP 4
	BRZ PresetIs4
	NULL
PresetIs1:
	Send4("Preset 1 Pressed")
	NULL
PresetIs2:
	Send4("Preset 2 Pressed")
	NULL
PresetIs3:
	Send4("Preset 3 Pressed")
	NULL
PresetIs4:
	Send4("Preset 4 Pressed")
	NULL
```
### Related
[LDX](Command-LDX) | [LDY](Command-LDY) | [STA](Command-STA) | [STX](Command-STX) | [STY](Command-STY)