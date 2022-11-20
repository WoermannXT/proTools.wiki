## Description:
Chargen creates a series of chars according to the supplied configuration.

## Requirements:
import re	#Regular Expressions
## Example:
- charge('{(tag)0-2}-{A-C}+[tag]') 
- 0-A+0
- 0-B+0
- 0-C+0
- 1-A+1
- 1-B+1
- 1-C+1
- 2-A+2
- 2-B+2
- 2-C+2


## Input:
- instr

## Return:
- Single Char or string according the configured instr

