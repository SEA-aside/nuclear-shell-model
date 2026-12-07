# Nuclear shell model of lead-208

This project calculates the neutron energy levels of lead-208 using a Woods–Saxon potential. With spin–orbit coupling added, it reproduces all seven observed nuclear magic numbers: 2, 8, 20, 28, 50, 82 and 126.

![Neutron single-particle levels in lead-208](level_diagram.png)

## What it does

Each neutron is treated as moving independently in an average nuclear potential. I solve the radial Schrödinger equation

$$-\frac{\hbar^2}{2m}\frac{d^2u}{dr^2} + \left[ V(r) + \frac{\hbar^2 l(l+1)}{2mr^2} + V_{ls}(r)\,\frac{\langle \vec l\cdot\vec s\,\rangle}{\hbar^2} \right] u = E\,u$$

by writing the second derivative as a finite difference on a grid of 1500 points. This turns the equation into a tridiagonal matrix, and diagonalising it gives the energies and wavefunctions. The potential has the Woods–Saxon form

$$V(r) = -\frac{V_0}{1 + e^{(r-R)/a}}, \qquad R = r_0 A^{1/3}$$

with $V_0 = 44.0$ MeV, $r_0 = 1.25$ fm and $a = 0.65$ fm. The spin–orbit term peaks at the nuclear surface and has strength $V_{ls}^0 = 25$ MeV.

## Results

| | Shell closures found |
|---|---|
| Woods–Saxon only | 2, 8, 20, 40, 58, 92, 138 |
| With spin–orbit coupling | 2, 8, 20, 28, 50, 82, 126 |
| Observed magic numbers | 2, 8, 20, 28, 50, 82, 126 |

- Without spin–orbit coupling the model only agrees with experiment up to 20.
- With it, every magic gap is at least 2.23 MeV, and every other gap among the filled levels is at most 1.67 MeV.
- The last filled level, $3p_{1/2}$, comes out at $-6.35$ MeV. The measured energy needed to remove a neutron from lead-208 is 7.37 MeV, so the model is about 1 MeV out.

## Checks

- The solver reproduces the exact harmonic oscillator energies, $E = \hbar\omega(2n_r + l + \tfrac32)$, to within 0.002 MeV.
- Halving the grid spacing, or increasing the box from 25 to 35 fm, changes the energies by about 0.001 MeV.

## Limitations

Each neutron is treated as independent in a fixed potential, so pairing and other residual interactions are ignored. There is no Coulomb term, so only neutrons are described. The parameters, especially the spin–orbit strength, are chosen to match data rather than derived from the nucleon–nucleon force. Self-consistent methods such as nuclear density functional theory remove that last limitation.

## Running it

```
pip install -r requirements.txt
jupyter notebook shell_model.ipynb
```

Then choose Kernel, Restart & Run All. It takes about 30 seconds.

## References

1. M. G. Mayer, *Physical Review* **75**, 1969 (1949).
2. O. Haxel, J. H. D. Jensen and H. E. Suess, *Physical Review* **75**, 1766 (1949).
3. K. S. Krane, *Introductory Nuclear Physics*, Wiley (1988).
4. A. Bohr and B. R. Mottelson, *Nuclear Structure, Volume I*, Benjamin (1969).
5. M. J. Martin, *Nuclear Data Sheets* **108**, 1583 (2007), via NNDC ENSDF.

Sam Elmi Aliabadi, MPhys Physics, Cardiff University
