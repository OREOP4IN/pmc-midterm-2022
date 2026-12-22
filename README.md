# C programming midterm, 2022

My answers to the midterm exam (*UTS*) of the C problem-solving course at Institut Teknologi Bandung, March 2022.

| Folder | Task | Status |
|---|---|---|
| `UTS` | Takes digits from an 8-digit number, converts them to binary and evaluates three bitwise expressions | Works |
| `UTS2` | Reads accelerating voltages from a file and calculates each electron's relativistic mass and speed | Works |
| `UTS3` | Derives a resistor and capacitor from an 8-digit number and prints 1,024 points of the RC charging curve | Works |
| `UTS4` | Loads a population table from a CSV file | Unfinished, does not compile |

## Build and run

Use GCC. The extra options are needed because the code leaves out a header and mixes pointer types, which recent GCC versions reject.

```bash
FLAGS="-std=gnu11 -include string.h -Wno-incompatible-pointer-types"
gcc $FLAGS UTS/main.c  -o uts1 -lm
gcc $FLAGS UTS2/main.c -o uts2 -lm
gcc $FLAGS UTS3/main.c -o uts3 -lm
```

- `uts1` and `uts3` ask for an 8-digit number, such as `12345678`.
- `uts2` asks for a filename. Enter `UTS2/voltage.txt`.
