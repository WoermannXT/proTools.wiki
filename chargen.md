Chargen creates a series of chars according to the supplied configuration.

Input:
- instr

Output:
- Single Char or Series of chars according the configured instr

Example:
- charge('{(tag)0-2}-{A-C}+[tag]') 

Result:
- 0-A+0
- 0-B+0
- 0-C+0
- 1-A+1
- 1-B+1
- 1-C+1
- 2-A+2
- 2-B+2
- 2-C+2

