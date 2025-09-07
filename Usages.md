CACA Usage
Run CACA with these commands:
Basic Analysis:
./caca -f encrypted_file.bin -i 5

Command Line Options:

-f, --file <file>: Input file.
-a, --ascii: Treat as ASCII (default: binary).
-o, --output <file>: Output prefix.
-i, --iterations <n>: CA iterations (default: 5).
-t, --threads <n>: Thread count (0=auto).
-r, --ca-rules <r1,r2>: CA rules (e.g., 30,110,150).
-v, --verbose: Show performance metrics.
-h, --help: Display help.

Examples:
./caca -f encrypted.bin
./caca_fast -f large_encrypted.bin -t 8 -v

Batch process with run_all.sh after chmod +x run_all.sh.