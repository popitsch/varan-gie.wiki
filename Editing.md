

### Telomeric coordinates
You can use the logical names "qter" and "pter" when entering interval coordinates or when importing via copy&paste via the "Import Intervals" dialog. Pter will be interpreted as genomic coordinate "0", qter as the chromosome length (i.e., the rightmost coordinate on this chromosome).

NOTE: the algorithm to calculate the number of breakpoints will ignore interval endpoint equal to qter/pter which means that it will, e.g., count only one breakpoint per telomeric interval.

### Relative coordinates
You can use relative coordinates such as "+100", "-10000" when entering interval coordinates in the "Genomic Intervals" dialog. 
