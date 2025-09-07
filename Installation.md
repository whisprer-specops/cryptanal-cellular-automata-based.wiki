CACA Installation
Install CACA with the following commands:
Standard Build:
g++ -std=c++17 -O3 -march=native -o caca caca_main.cpp -lm -pthread

Optimized Build with OpenMP:
g++ -std=c++17 -O3 -march=native -fopenmp -o caca_fast caca_optimized.cpp -lm -pthread

Maximum Performance Build (AVX2):
g++ -std=c++17 -O3 -march=native -mavx2 -mfma -fopenmp -funroll-loops -o caca_fast caca_optimized.cpp -lm -pthread

Windows (MinGW):
g++ -std=c++17 -O3 -march=native -o caca.exe caca_main.cpp -lm -pthread

Ensure a compatible C++ compiler (e.g., g++) and required libraries (math, pthread) are installed.