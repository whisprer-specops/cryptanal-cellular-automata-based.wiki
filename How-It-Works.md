CACA How It Works
CACA analyzes encrypted data using cellular automata (CA). Process:

Input: Loads binary or ASCII data.
CA Application: Applies rules (e.g., 30, 150) to byte-level grids, iterating to reveal patterns.
Math: Uses entropy (H = -Σplog₂p), MSE = Σ(xᵢ-yᵢ)²/n, PSNR = 10log₁₀((255²)/MSE), SSIM = (2μₓμᵧ+c₁)(2σₓᵧ+c₂)/((μₓ²+μᵧ²+c₁)(σₓ²+σᵧ²+c₂)).
Science: CA evolves states based on 8-neighborhood rules, detecting non-randomness.
Output: Statistical metrics (entropy, IC) and processed data.

Iterative CA processing amplifies subtle flaws in weak encryptions (e.g., XOR).