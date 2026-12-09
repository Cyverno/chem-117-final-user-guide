# CHEM 117 Final Exam App: User Guide

The CHEM 117 Final app puts the course notes and a set of chemistry solvers for the final
exam on your TI-84 Plus CE. It covers chapters 1 to 7 (review), 8, 10, 12, 13, 14, 15
(acids and bases) and 16 (buffers and titrations).

The app has three kinds of things in it:

- **Notes:** the key ideas of each chapter, page by page (electrolytes, solubility rules,
  sign conventions, rate laws, strong vs weak acids, the Henderson-Hasselbalch equation,
  and more).
- **Solvers:** small calculators that ask for the values in a problem and show the answer,
  such as a % yield, a weak acid pH, a buffer, a titration curve point, a rate law from a
  table of experiments, or a full ICE table.
- **Formula sheet:** the constants and the main equations of every chapter.

Use the solvers to check your own work. A solver only knows what you type in, and it shows
answers rounded to 4 significant figures.

## Contents

1. [Start and quit](#1-start-and-quit)
2. [If it seems stuck](#2-if-it-seems-stuck)
3. [Getting around](#3-getting-around)
4. [Typing in values](#4-typing-in-values)
5. [Reading results](#5-reading-results)
6. [What's where](#6-whats-where)
7. [Chapter by chapter](#7-chapter-by-chapter)
    - [CH1-7 Review](#ch1-7-review) · [CH8 Aqueous reactions](#ch8-aqueous-reactions) ·
      [CH10 Enthalpy](#ch10-enthalpy) · [CH12 Entropy and ΔG](#ch12-entropy-and-δg) ·
      [CH13 Kinetics](#ch13-kinetics) · [CH14 Equilibrium](#ch14-equilibrium) ·
      [CH15 Acids and bases](#ch15-acids-and-bases) · [CH16 Buffers](#ch16-buffers) ·
      [More menu](#more-menu)
8. [What it changes on your calculator](#8-what-it-changes-on-your-calculator)
9. [Limits](#9-limits)
10. [Troubleshooting](#10-troubleshooting)
11. [Setup: loading the app](#11-setup-loading-the-app)

## 0. Get the app

The calculator files and loading instructions are in [INSTALL.md](INSTALL.md). The earlier apps are in [midterm-1-oct17](midterm-1-oct17) (chapters 1 to 7) and [midterm-2-nov17](midterm-2-nov17) (chapters 8, 10, 12, 13, 14), each with its own guide.

## 1. Start and quit

### Start the app

Press **PRGM**, choose **CHEMFIN**, and press **ENTER** twice. The main menu
**CHEM 117 FINAL** appears. The other programs in the list (the ones that start with `ZF`)
are parts of the app. CHEMFIN runs them for you; don't start them yourself.

### Quit

On the main menu choose **MORE, QUIT ►**, then **QUIT**. The screen shows
`CHEM FINAL CLOSED.` and the app deletes the temporary lists and matrices it made.

### Exams

Press-to-Test (exam mode) turns off all programs, so the app can't be used during an exam
that requires it.

## 2. If it seems stuck

The app is written in TI-BASIC, the calculator's own built-in programming language, so it
runs inside the calculator's operating system rather than as separate machine code. That
means you can always stop it:

**If it ever seems stuck, press ON.** The calculator stops the app and shows a short menu;
choose **1: Quit**. You never need the reset button on the back.

Before you press ON, check whether it's just working:

- While the app is calculating, the calculator's busy indicator moves in the status bar
  at the top of the screen. Some steps take a moment: checking a value like `1.5E-3` takes
  about a second, and reading a formula like `(NH4)2SO4` can take up to 2 seconds. Wait for
  the indicator to stop.
- Keys you press while it's working are thrown away on purpose, so an extra ENTER can't skip
  past an answer. Press the key again once the screen is ready.

Pressing ON doesn't lose anything you need: start the app again and pick up where you were.

## 3. Getting around

The main menu has one item per chapter, and the last item opens a second menu:

| # | Item | What's in it |
|---|---|---|
| 1 | CH1-7 REVIEW | empirical formula, % yield, solutions, light and electrons, electron configuration, VSEPR, formal charge |
| 2 | CH8 AQUEOUS REACTIONS | molarity, dilution, titration, precipitates, solubility, oxidation numbers |
| 3 | CH10 ENTHALPY | q = mcΔT, calorimetry, work and ΔE, ΔH° from ΔHf°, Hess's law |
| 4 | CH12 ENTROPY & ΔG | ΔG = ΔH - TΔS, ΔS° and ΔG° from tables, S = kB lnW |
| 5 | CH13 KINETICS | rates, rate laws, integrated laws, half-life, Arrhenius |
| 6 | CH14 EQUILIBRIUM | K and Q, ICE tables, Kp and Kc, van't Hoff, Le Chatelier |
| 7 | CH15 ACIDS & BASES | pH, strong and weak acids and bases, Ka and Kb, salts |
| 8 | CH16 BUFFERS | Henderson-Hasselbalch, preparing a buffer, titration pH |
| 9 | MORE, QUIT ► | molar mass, formula sheet, typing help, QUIT |

Each chapter menu starts with **NOTES**, then that chapter's solvers, and ends with
**◄BACK**.

### Keys

| To do this | Press |
|---|---|
| Pick a menu item | its number, or the arrows and **ENTER** |
| Go back one menu | the **◄BACK** item. Shortcut: **up** jumps to the last item, then **ENTER** |
| Answer a prompt | type the value and press **ENTER** |
| Leave a results screen | any key (`[ENTER]` in the bottom corner means it's waiting) |
| Notes: next page | **ENTER**, **down**, **right**, or any other key except CLEAR, up and left |
| Notes: previous page | **up** or **left** |
| Notes: leave | **CLEAR**, or go to the next page from the last one |
| Stop the app at any time | **ON**, then **1: Quit** |

### Notes pages

A notes topic is one or more pages. The page number shows in the top right corner, for
example `2/3`.

## 4. Typing in values

Every prompt checks what you type before it's used. If something is off, you get a short
message such as `NOT A NUMBER. USE 0-9 . E` and the same prompt again; a typo never ends in
an error screen.

| What | How | Examples |
|---|---|---|
| Numbers | as usual | `12`, `0.5`, `.5` |
| Negative | the **(-)** key or the minus key | `-3.5` |
| Scientific notation | **2nd**, **,** (EE) or the letter E | `6.02E23`, `3.7E-19` |
| Simple math | + - * / only | `25+273.15`, `2*1.008`, `120/40` |
| Temperatures | in kelvin; for °C add 273.15 | `25+273.15` |

Values must be between 1E-15 and 1E15 (or 0). That keeps every formula from overflowing.
Prompts for equilibrium constants (K, Ka, Kb, Kc, Kp), Q, W, A, [H3O+] and [OH-], frequencies,
photon energies, work functions and particle counts take any positive size.

### Formulas

Prompts that say `FORMULA OR g/mol:` take either a chemical formula or the molar mass
itself:

| Type | For |
|---|---|
| `NaCl`, `Ca(OH)2`, `Pb(NO3)2` | an ordinary formula |
| `(NH4)2SO4` | nested parentheses work |
| `CuSO4*5H2O` | a hydrate: use `*` for the dot |
| `58.44` | the molar mass, if you already know it |

**All caps works too** (`NACL`, `CA(OH)2`), which saves switching letter case. In all caps a
few pairs are read as two elements, because that's what they mean in almost every formula:
CO, CS, SC, PO, OS, HO, HF and IN (so `CO2` is carbon dioxide). For cobalt, cesium,
scandium and the others, type the second letter in lowercase: `CoCl2`.

Element symbols (empirical formula and electron configuration prompts) are typed the same
way: `C`, `Fe`, `FE`, or the atomic number.

## 5. Reading results

Results screens show the title of the tool on the first line, then one answer per line,
for example:

```
MOLARITY
M (mol/L)=6
MOLES=3
MOLAR MASS=40
```

- **4 significant figures.** Answers are rounded to 4 significant figures. Round to the
  right number of figures for your problem yourself.
- **Very big or small numbers** (like K = 2.3E-81) are worked out from their logarithm, so
  they show correctly instead of as 0 or an overflow.
- **Units** are in the label: `q (J)`, `ΔH° (kJ)`, `ΔS° (J/K)`, `Ea (kJ/mol)`.
- **Verdicts** are spelled out: `SPONTANEOUS BELOW`, `INSOLUBLE: PRECIPITATE`,
  `SHIFTS RIGHT`, `OXIDIZED`, `PARAMAGNETIC`, `TRIG. BIPYRAMID`.
- **More than 8 rows:** the screen ends with `MORE`; press a key for the rest.
- `[ENTER]` in the bottom corner means the screen is waiting. Any key goes back to the menu.

## 6. What's where

Find the tool for a question fast:

| The question asks for... | Go to |
|---|---|
| empirical or molecular formula from masses or percents | CH1-7 ► EMPIRICAL FORMULA |
| limiting reactant, theoretical or percent yield | CH1-7 ► MASS-MASS, % YIELD |
| molarity from % by mass and density, osmotic pressure | CH1-7 ► SOLUTIONS |
| λ, f, E of light; photoelectric effect; Bohr levels | CH1-7 ► LIGHT & ELECTRONS |
| electron configuration, unpaired electrons, magnetism | CH1-7 ► ELECTRON CONFIG. |
| molecular shape, hybridization, polarity | CH1-7 ► SHAPE & HYBRIDIZATION |
| formal charge | CH1-7 ► FORMAL CHARGE |
| molarity, grams to make a solution, volume, ion concentration | CH8 ► MOLARITY / GRAMS |
| dilution, how much water to add | CH8 ► DILUTION M1V1=M2V2 |
| concentration or volume from a titration | CH8 ► TITRATION |
| mass of precipitate, limiting reactant | CH8 ► PRECIPITATE MASS |
| is this salt soluble? | CH8 ► SOLUBLE OR NOT? |
| does mixing two solutions make a precipitate? | CH8 ► MIX 2 SALTS: PPT? |
| oxidation number of each element; oxidized or reduced | CH8 ► OXIDATION NUMBERS |
| heat, specific heat, temperature change | CH10 ► q=mcΔT |
| final temperature of a mixture, coffee cup, bomb calorimeter | CH10 ► CALORIMETRY |
| work, ΔE | CH10 ► WORK, ΔE=q+w |
| ΔH° of a reaction from ΔHf° values | CH10 ► ΔH°rxn FROM ΔHf° |
| combining reactions | CH10 ► HESS'S LAW (or CH14 ► COMBINE/REVERSE K for K) |
| heat released by some grams | CH10 ► HEAT FROM ΔH, GRAMS |
| ΔG at a temperature, when it's spontaneous, crossover T | CH12 ► ΔG=ΔH-TΔS |
| ΔH°, ΔS°, ΔG° and K all at once from a table | CH12 ► ALL FROM ΔHf° AND S° |
| ΔS° or ΔG° from table values | CH12 ► ΔS° FROM S° or ΔG° FROM ΔGf° |
| microstates W, S = kB lnW | CH12 ► S=kB lnW |
| ΔS of the surroundings or universe | CH12 ► ΔS SURR AND UNIV |
| one rate from another (coefficients) | CH13 ► RELATIVE RATES |
| rate law, orders and k from a table of experiments | CH13 ► RATE LAW FROM DATA |
| concentration after a time, time to reach a concentration | CH13 ► INTEGRATED RATE LAW |
| half-life | CH13 ► HALF-LIFE |
| reaction order from [A] vs t data | CH13 ► ORDER FROM [A] vs t |
| activation energy, k at another temperature | CH13 ► ARRHENIUS, Ea |
| K or Q, which way a reaction shifts | CH14 ► K OR Q, WHICH WAY? |
| equilibrium concentrations | CH14 ► ICE TABLE SOLVER |
| Kp from Kc or the reverse | CH14 ► Kp AND Kc |
| K from ΔG° or ΔG° from K | CH14 ► ΔG° AND K |
| K at another temperature | CH14 ► VAN'T HOFF (K vs T) |
| effect of a change on an equilibrium | CH14 ► LE CHATELIER |
| pH, pOH, [H3O+], [OH-] from each other | CH15 ► pH/pOH/[H3O+]/[OH-] |
| pH of a strong acid or base (even a very dilute one) | CH15 ► STRONG ACID/BASE pH |
| pH or % ionization of a weak acid or base | CH15 ► WEAK ACID/BASE pH |
| Ka or Kb from a measured pH or % ionization | CH15 ► Ka OR Kb FROM pH, % |
| convert Ka, Kb, pKa, pKb | CH15 ► Ka, Kb, pKa, pKb |
| pH of a salt solution (NaF, NH4Cl, ...) | CH15 ► SALT SOLUTION pH |
| which acid or base is stronger | CH15 ► RANK ACIDS OR BASES |
| buffer pH | CH16 ► BUFFER pH (H-H) |
| ratio of base to acid for a target pH | CH16 ► RATIO FOR A TARGET pH |
| grams of each form to make a buffer | CH16 ► PREPARE A BUFFER (g) |
| pH after adding strong acid or base to a buffer | CH16 ► ADD STRONG ACID/BASE |
| pH at any point of a titration | CH16 ► TITRATION pH |
| which acid to choose for a buffer at some pH | CH16 ► PICK THE BEST ACID |
| molar mass, mass percent | MORE ► MOLAR MASS |

## 7. Chapter by chapter

Each tool below lists what it asks for, in order, and what it shows. The examples are
problems from the review sheets and the practice exam, and the answers are what the app
shows.

### CH1-7 Review

**NOTES:** moles and stoichiometry, light and the photoelectric effect, electron
configuration, periodic trends, Lewis structures and formal charge, VSEPR and
hybridization, polarity and intermolecular forces.

#### EMPIRICAL FORMULA

Asks how many elements (2 to 5), then for each one its symbol and its mass or percent
(`SYMBOL=`, `MASS OR % (>0)=`). At the end it asks for the molar mass (0 to skip). It shows
the empirical formula and its mass, the molecular formula (when you gave a molar mass that
is a whole multiple of the empirical mass), and the mole ratios (smallest = 1). If no small
whole-number ratio fits, it says so and suggests checking the data or using more digits.

*Example:* K 47 %, C 14.5 %, O 38.5 % with molar mass 166.22 gives the empirical formula
`KCO2` and the molecular formula `K2C2O4`.

#### MASS-MASS, % YIELD

Asks for 1 or 2 reactants. For each: the coefficient, the formula or molar mass, and the
grams. Then the product's coefficient and formula, and the actual grams (0 if unknown).
It shows the limiting reactant, theoretical moles and grams, the grams and moles of excess
left over, and the percent yield when you gave an actual mass.

*Example:* reactant 1 is 150 g of a 40 g/mol compound, reactant 2 is 300 g of a 60.1 g/mol
compound, the product is 82 g/mol, all coefficients 1: `LIMITING: REACTANT 1` and
`THEOR. YIELD g=307.5`, with `EXCESS LEFT g=74.62`.

#### SOLUTIONS

- **M FROM % AND DENSITY:** % solute by mass, density (g/mL), formula of the solute. Shows
  molarity and molality (e.g. 35 % HCl, density 1.2: `M=11.52`, molality 14.77).
- **π=iMRT (OSMOTIC):** solve for π (asks i, molarity, T in K) or solve for molarity (asks π
  in atm, i, T in K).

#### LIGHT & ELECTRONS

- **λ, f, E OF LIGHT:** pick what you have (λ in nm, f in Hz, E per photon, or E in
  kJ/mol). It shows λ in m and nm, f, E per photon and E in kJ/mol, and the region of the
  spectrum (radio, microwave, infrared, visible, UV, X-ray, gamma).
- **PHOTOELECTRIC EFFECT:** KE of the ejected electron from the light's λ and the work
  function Φ (says `NO e- EJECTED` below threshold); threshold λ0 from Φ; or Φ from λ0.
- **BOHR H ATOM:** initial and final n (1 to 12). Shows ΔE, λ, whether light is emitted or
  absorbed, and the series (Lyman, Balmer or Paschen) when the lower level is n = 1, 2 or 3.

#### ELECTRON CONFIG.

Type an element symbol or its atomic number (1 to 86), then the charge (0 for the atom, from
-8 to 8).
It shows the electron count, the configuration in noble-gas notation (with the exceptions
Cr, Cu, Nb, Mo, Ru, Rh, Pd, Ag, La, Ce, Gd, Pt and Au), the valence electrons, the unpaired
electrons, and paramagnetic or diamagnetic. Cations lose electrons from the highest n first.

*Example:* Fe with charge 3 gives `[Ar]3d5`, `UNPAIRED e-=5`, `PARAMAGNETIC`.

#### SHAPE & HYBRIDIZATION

Asks for the number of bonded atoms (1 to 6) and lone pairs on the central atom (0 to 3),
then, when there are 2 or more bonded atoms, whether the outer atoms are all the same
(`1` = same, `2` = not). Count a double or triple bond as 1. It shows the number of electron
groups, the electron geometry, the molecular shape, the hybridization, the bond angle, and
POLAR or NONPOLAR. After a key press it asks `1=ANOTHER  2=BACK`. A combination that
doesn't exist (like 6 bonded atoms with 1 lone pair) gets a message instead. With 1 bonded
atom (a diatomic like HF) it just says `LINEAR, 180` and asks again.

*Example:* 5 bonded, 0 lone pairs: `TRIG. BIPYRAMID`, `sp3d`, `NONPOLAR`.

#### FORMAL CHARGE

Asks for the atom's valence electrons, nonbonding electrons (dots) and bonds (lines).
Shows the formal charge, then offers another atom.

*Example:* N in HNC (5, 0, 4) gives `FORMAL CHARGE=1`.

### CH8 Aqueous reactions

**NOTES:** molarity and dilution, electrolytes, strong acids and bases, net ionic
equations, solubility rules, titration steps, oxidation number rules, redox and
balancing.

#### MOLARITY / GRAMS

Pick what to find:

| Item | Asks for | Shows |
|---|---|---|
| MOLARITY (M) | formula or g/mol, grams, volume (mL) | moles, molarity |
| GRAMS NEEDED | formula or g/mol, molarity, volume (mL) | moles, grams |
| VOLUME (mL) | formula or g/mol, grams, molarity | moles, volume |
| MOLES FROM M AND V | molarity, volume (mL) | moles |
| ION CONCENTRATION | salt molarity, how many of that ion per formula | ion concentration |

*Example (practice question 1):* 120 g of NaOH in 500 mL. Choose MOLARITY (M), type `NAOH`,
`120`, `500`. It shows `M (mol/L)=6`, `MOLES=3` and `MOLAR MASS=40`.

*Example:* grams of CuSO4 for 250 mL of 0.125 M. Choose GRAMS NEEDED, type `CUSO4`,
`0.125`, `250`. It shows `GRAMS=4.988`.

For ion concentration, count the ion in the formula: in Na2SO4 there are 2 Na+ and 1
SO4 2-. So 0.1 M Na2SO4 has `[ION]=0.2` M of Na+.

#### DILUTION M1V1=M2V2

Pick the unknown: M2 (final concentration), V1 (stock volume), V2 (final volume) or M1
(stock concentration), then type the other three. Use the same volume units for both
volumes. It also shows how much water to add.

*Example (practice question 3):* how much 12 M stock makes 500 mL of 3 M? Choose
V1 (STOCK VOLUME), type `12`, `3`, `500`. It shows `V1=125` and `WATER ADDED=375`.

#### TITRATION

Uses Ma × Va × #H = Mb × Vb × #OH. #H is the number of H+ per acid (HCl 1, H2SO4 2) and
#OH the number of OH- per base (NaOH 1, Ba(OH)2 2).

| Item | Finds |
|---|---|
| ACID MOLARITY | acid M, from acid mL and the base |
| BASE MOLARITY | base M, from the acid and base mL |
| mL OF ACID NEEDED | acid volume |
| mL OF BASE NEEDED | base volume |
| ANY REACTION (COEFS) | any titration aT + bX, from the coefficients |

*Example (practice question 16):* 50 mL of HCl takes 37 mL of 0.125 M Ba(OH)2. Choose ACID
MOLARITY, type `1` (#H), `50` (acid mL), `2` (#OH), `0.125`, `37`. It shows
`ACID M=0.185`.

#### PRECIPITATE MASS

Finds the mass of precipitate from one or two reactants, with the limiting reactant and
how much of the other is left. Use the coefficients of the **net ionic equation**.

1. How many reactants are given (1 or 2).
2. For each one: given as M and mL (1) or as grams (2), then those values (and the
   formula, for grams), how many of the reacting ion are in one formula unit, and the ion's
   coefficient in the equation.
3. The product's coefficient and formula.

*Example (practice question 7):* 10.79 g of Ag with excess chloride. Type `1` reactant,
given as `2` (grams), `10.79`, `AG`, `1` ion per formula, coefficient `1`, product
coefficient `1`, `AGCL`. It shows `GRAMS PRODUCT=14.34`.

#### SOLUBLE OR NOT?

Pick the cation from a list of 8 groups and the anion from a list of 6. It shows SOLUBLE or
INSOLUBLE and the rule that decides it. The lists group ions the way the rules do (for
example "other metals: Mg, Fe, Cu, Zn, Al").

*Example:* PbSO4 (cation 4, anion 3) is `INSOLUBLE`.

#### MIX 2 SALTS: PPT?

Pick the cation and anion of salt 1, then of salt 2. The ions swap partners; the app checks
both new pairs and says which one, if either, is the precipitate.

*Example:* Pb(NO3)2 + Na2SO4 gives `CATION 1+ANION 2:` `INSOLUBLE: PRECIPITATE` (PbSO4).

#### OXIDATION NUMBERS

- **O.N. IN A FORMULA:** type the formula, then its charge (0 if neutral, `-1` for MnO4-).
  It shows the oxidation number of every element. It uses the rules in priority order (F,
  group 1, group 2, Al/Zn/Ag, H, O, then Cl/Br/I) and works out the last element from the
  charge. If two elements have no rule (like Cu and S in CuSO4), it asks you for one of them.
  An element in two different places (N in NH4NO3) shows the average.
- **OXIDIZED OR REDUCED?:** type one element's oxidation number before and after, and how
  many atoms of it. It shows OXIDIZED or REDUCED and the electrons lost or gained.

*Examples:* Fe(OH)3 gives Fe 3, O -2, H 1. MnO4 with charge `-1` gives Mn 7. NaH gives
H -1.

### CH10 Enthalpy

**NOTES:** endothermic and exothermic, signs of q, w and ΔE, enthalpy and ΔHf°, Hess's law,
calorimetry.

#### q=mcΔT

Pick the unknown: q (heat), mass m, specific heat c, or ΔT and final T. c of water is
4.184 J/(g·°C). For mass or c you type ΔT (final minus initial); q and ΔT need the same
sign.

*Example:* 50 g of water from 20 to 30 °C. Choose q (HEAT), type `50`, `4.184`, `20`, `30`.
It shows `q (J)=2092`.

#### CALORIMETRY

| Item | Asks for | Shows |
|---|---|---|
| MIX: FINAL TEMP | mass, c and T of each of two things | final temperature |
| MIX: FIND c (METAL) | metal mass and start T, water mass, c and start T, final T | the metal's c |
| COFFEE CUP: ΔHrxn | solution mass, c, T initial and final, mol reacted | q of the solution and the reaction, ΔH (kJ/mol), endo or exo |
| BOMB: q=-CΔT | calorimeter C (kJ/°C), ΔT, sample grams and formula | q, kJ per gram and kJ per mol |

*Example:* 100 g of water at 80 °C mixed with 100 g at 20 °C. Choose MIX: FINAL TEMP, type
`100`, `4.184`, `80`, `100`, `4.184`, `20`. It shows `T FINAL=50`.

#### WORK, ΔE=q+w

- **w=-PΔV:** pressure (atm) and the initial and final volumes (L). It shows w in L·atm and
  J. A gas that expands does work, so w < 0.
- **ΔE FROM q AND PΔV:** q (J), pressure and volumes.
- **ΔE=q+w: FIND ONE:** type any two of ΔE, q and w (same units).

*Example:* 2 atm, from 1 L to 5 L. It shows `w (L atm)=-8` and `w (J)=-810.6`.

#### ΔH°rxn FROM ΔHf°

ΔH° = Σ n ΔHf°(products) - Σ n ΔHf°(reactants). It asks for the **products** first, then
the **reactants**: how many, and for each one its coefficient and ΔHf°. Elements in their
standard state have ΔHf° = 0, but still count them.

*Example (10.91):* products 3 × 0 and 4 × -241.8, reactants 2 × 95.35 and 1 × 9.2: type
`2`, `3`, `0`, `4`, `-241.8`, then `2`, `2`, `95.35`, `1`, `9.2`. It shows
`ΔH° (kJ)=-1167`.

#### HESS'S LAW

Type the number of steps, then each step's ΔH and the factor you multiply it by (use a
negative factor for a reversed step, `0.5` for half). It shows the total.

*Example:* step 1, ΔH -100 reversed (factor `-1`); step 2, ΔH 50 doubled (factor `2`). It
shows `ΔH TOTAL (kJ)=200`.

#### HEAT FROM ΔH, GRAMS

- **GRAMS ► HEAT:** ΔH of the reaction, the coefficient of the substance, its formula, and
  the grams used. Shows the heat.
- **HEAT ► GRAMS:** the same, with the heat wanted instead of grams.

#### PHASE CHANGE q=nΔH

Formula, grams, and ΔH (kJ/mol) of fusion or vaporization. Shows q.

### CH12 Entropy and ΔG

**NOTES:** entropy basics, ranking S°, predicting the sign of ΔS, ΔG and spontaneity (the
ΔH/ΔS table), the laws of thermodynamics.

#### ΔG=ΔH-TΔS

Type ΔH in **kJ** and ΔS in **J/K**: the app converts.

| Item | Shows |
|---|---|
| ΔG AT A TEMPERATURE | ΔG, spontaneous or not, and the spontaneity range |
| CROSSOVER T (ΔG=0) | T = ΔH/ΔS, and whether it's spontaneous above or below it |
| ΔH | ΔH from ΔG, ΔS and T |
| ΔS | ΔS from ΔG, ΔH and T |

*Example (12.66):* ΔH = -146.5 kJ, ΔS = -269.8 J/K. Choose CROSSOVER T, type `-146.5`,
`-269.8`. It shows `T CROSS (K)=543` and `SPONTANEOUS BELOW T CROSS`.

#### ALL FROM ΔHf° AND S°

The fastest tool for a table problem. For products, then reactants: how many, and for each
one its coefficient, ΔHf° and S°. Then the temperature. It shows ΔH°, ΔS°, ΔG°, K and the
crossover temperature.

*Example (practice question 17):* 2 H2(g) + O2(g) → 2 H2O(g) at 298.15 K. Products: `1`
(how many); then for H2O `2`, `-241.8`, `188.7`. Reactants: `2`; then for H2 `2`, `0`,
`130.6`, and for O2 `1`, `0`, `205`. Then `298.15`. It shows `ΔG° (kJ)=-457.1` and
`ΔS° (J/K)=-88.8`.

#### ΔS° FROM S° and ΔG° FROM ΔGf°

The same as ΔH°rxn FROM ΔHf°, with S° (J/K·mol) or ΔGf° (kJ/mol). Elements in their
standard state have ΔGf° = 0, but S° is **not** 0.

#### S=kB lnW

| Item | Asks for |
|---|---|
| S FROM W | W (microstates) |
| S FROM W=x^N | x (ways each particle can be) and N (particles) |
| W FROM S | S (J/K) |
| ΔS FROM W1 AND W2 | W at the start and the end |

*Example:* 100 particles that can each be 4 ways. Choose S FROM W=x^N, type `4`, `100`. It
shows `S (J/K)=1.914E-21`.

#### ΔS SURR AND UNIV

ΔH and ΔS of the system and T. Shows ΔS surroundings = -ΔH/T, ΔS universe, and whether it's
spontaneous.

#### SIGN OF ΔS

Moles of gas on each side. Shows whether ΔS is likely positive or negative.

### CH13 Kinetics

**NOTES:** rates and stoichiometry, rate laws and orders (with units of k), integrated rate
laws, half-life, Arrhenius, catalysts and mechanisms.

#### RELATIVE RATES

Rate = -(1/a) Δ[A]/Δt = (1/c) Δ[C]/Δt. Type the coefficient of the species you know and its
Δ[ ]/Δt. It shows the rate of reaction. Then choose **1** (another species), type that
species' coefficient and whether it's a reactant (1) or a product (2). Repeat for as many
species as you need, and choose **2** when you're done.

*Example (practice question 12):* Δ[ ]/Δt = -0.45 M/s for a species with coefficient 2.
Type `2`, `-0.45`, then `1` (another species), `1` (its coefficient), `2` (product). It
shows `Δ[ ]/Δt (M/s)=0.225` `(PRODUCT: POSITIVE)`.

#### AVERAGE RATE

[X] at the start and end, the start and end times, and X's coefficient.

#### RATE LAW FROM DATA

Type the number of reactants (1 to 3) and experiments, then each experiment's
concentrations and rate. It shows the order in each reactant, the overall order and k with
its units. It fits all the experiments at once, so a table where two concentrations change
between rows still works.

*Example (practice question 18):* 3 reactants, 4 experiments. It shows `ORDER IN [A]=1`,
`ORDER IN [B]=1`, `ORDER IN [C]=2`, `OVERALL ORDER=4`, `k=12`.

#### INTEGRATED RATE LAW

Pick zero, first or second order, then what to solve for: [A] at time t, [A]0, k or the time
t. It also shows the half-life and the percent reacted.

*Example (13.61):* first order, [A]0 = 0.5 M, k = 6.32E-4 s⁻¹, t = 3600 s. It shows
`[A] AT t (M)=0.05139` and `REACTED (%)=89.72`.

#### HALF-LIFE

t1/2 from k, k from t1/2 (pick the order, 1 = zero, 2 = first, 3 = second), or the amount
left after some time for a first-order reaction.

#### ORDER FROM [A] vs t

Type the number of points, then each time and [A]. It compares the straight-line fits of
[A], ln[A] and 1/[A] against t (r² of each) and says which order fits.

#### ARRHENIUS, Ea

| Item | Asks for |
|---|---|
| 2 TEMPS: FIND Ea | k1, T1, k2, T2 |
| 2 TEMPS: FIND k2 | k1, T1, Ea, T2 |
| 2 TEMPS: FIND T2 | k1, T1, k2, Ea |
| k=Ae^(-Ea/RT) | any three of k, A, Ea and T |
| Ea AND A FROM DATA | several (T, k) points: fits ln k vs 1/T |

Temperatures are in K and Ea in kJ/mol.

*Example (practice question 14):* k = 0.282 at 277 °C, 0.45 at 327 °C. Choose
2 TEMPS: FIND Ea, type `0.282`, `277+273.15`, `0.45`, `327+273.15`. It shows
`Ea (kJ/mol)=25.6`.

### CH14 Equilibrium

**NOTES:** writing K (leave out solids and liquids), the size of K and Q vs K, changing K,
Le Chatelier, ICE table steps, K, ΔG° and temperature.

#### K OR Q, WHICH WAY?

Type the number of reactants and products (0 to 6 each), then each one's coefficient and
concentration (or pressure). It shows the value of K or Q, then asks `1 YES (Q VS K)` or
`2 NO`. If you choose 1, type K: it says whether the reaction shifts left, right, or is at
equilibrium.

#### ICE TABLE SOLVER

Type the number of reactants and products (up to 3 each), each one's coefficient and
starting concentration (0 is fine), then K. It solves for x exactly and shows x and every
equilibrium concentration. If the reaction has to go backwards, it says `(WENT LEFT, x<0)`.

The results name the species by position: `[R1]` is the first reactant you typed, `[P1]`
the first product, and so on.

*Example:* H2 + I2 ⇌ 2 HI, 0.5 M each of H2 and I2, no HI, K = 50. It shows `x=0.3898`,
`[R1]=0.1102`, `[R2]=0.1102` and `[P1]=0.7795`.

#### Kp AND Kc

Kp = Kc(RT)^Δn, where Δn = moles of gas products - moles of gas reactants. Type K, Δn and T.

#### COMBINE/REVERSE K

Number of steps, then each step's K and factor (`-1` reverses it, `2` doubles it, `0.5`
halves it). Shows the overall K.

#### ΔG° AND K

ΔG° = -RT lnK. K from ΔG°, ΔG° from K, or ΔG = ΔG° + RT lnQ from ΔG°, T and Q.

#### VAN'T HOFF (K vs T)

K at a new temperature, ΔH° from two K values, or the temperature that gives a certain K.

#### LE CHATELIER

Pick the change: add or remove a reactant or product, decrease or increase the volume,
change the temperature, or a catalyst, inert gas or solid. It may ask a follow-up (moles of
gas on each side, endo or exo) and then says which way the reaction shifts and why.

### CH15 Acids and bases

**NOTES:** acids, bases and conjugate pairs; strong vs weak; strength trends (binary acids,
oxyacids); pH, pOH and Kw; the steps for a weak acid pH; % ionization and the size of K;
which salts are acidic, basic or neutral.

Wherever a tool asks for **Ka** or **Kb** it first asks `CHOICE=`: `1` to type K itself,
`2` to type pKa or pKb. The answer is checked (pK must be between -10 and 40).

#### pH/pOH/[H3O+]/[OH-]

Pick what you have (pH, pOH, [H3O+] or [OH-]) and type it. It shows pH, pOH, both
concentrations, and acidic, basic or neutral.

#### STRONG ACID/BASE pH

Strong acid or strong base: molarity, then H+ (or OH-) per formula (HCl 1, H2SO4 first
proton 1, Ba(OH)2 2). It shows pH, pOH and the ion concentrations. For a very dilute
solution (pH within 1 of 7) it adds `VERY DILUTE: WATER ADDS` and an exact pH that includes
the water's own ions.

#### WEAK ACID/BASE pH

Pick a weak acid or a weak base, give Ka (or pKa) or Kb (or pKb) and the starting
concentration. It solves the quadratic exactly (no 5 % shortcut needed) and shows:

- `pH (EXACT)`, pOH, [H3O+], [OH-]
- `IONIZED (%)`
- `pH (x<<C)`, the answer you'd get with the usual approximation
- whether `C/K>500` says the approximation is fine

*Example:* 0.15 M HNO2 with Ka 4E-4 (practice exam problem 32) gives `pH (EXACT)=2.122`,
`IONIZED (%)=5.032` and `C/K<500: USE EXACT pH`.

#### Ka OR Kb FROM pH, %

- **WEAK ACID, GIVEN pH** or **WEAK BASE, GIVEN pH:** starting concentration and the
  measured pH. Shows Ka (or Kb), pKa (or pKb), the % ionization, the pH and pOH, and the
  value you'd get with the x<<C approximation.
- **GIVEN % IONIZATION:** acid or base, starting concentration, % ionized. Shows the same
  rows.

If the pH is impossible for that concentration (for example a weak acid with a pH at or
above the strong-acid value) it says `THOSE VALUES DON'T FIT` and asks again.

#### Ka, Kb, pKa, pKb

Type any one of the four. It shows all four (using Ka × Kb = 1E-14 for the conjugate pair).

#### SALT SOLUTION pH

- **ANION OF A WEAK ACID** (NaF, NaCH3COO, ...): give the Ka of the parent acid and the salt
  concentration. It uses Kb = Kw/Ka and shows pH, pOH, the hydrolysis constant K, and the
  % that reacted.
- **CATION OF A WEAK BASE** (NH4Cl, ...): give the Kb of the parent base and the salt
  concentration. It uses Ka = Kw/Kb.

#### RANK ACIDS OR BASES

Asks how many (2 to 5), acids or bases, and K values or pK values, then each one. It
shows the acids (or bases) strongest first, using the numbers in the order you typed
them (`1>2>3`), and the conjugates ranked the other way round.

### CH16 Buffers

**NOTES:** what a buffer is; Henderson-Hasselbalch; preparing a buffer; adding strong acid
or base; the points of a titration curve (start, buffer region, half-equivalence,
equivalence, past equivalence).

In this chapter "acid form" means HA (or BH+) and "base form" means A- (or B). The tools
for an acid buffer ask for the **Ka** of the acid (as K or pK); the tools for a base buffer
ask for the **Kb** of the base and convert it with pKa = 14 - pKb. PREPARE A BUFFER always
asks for the Ka of the acid form.

#### BUFFER pH (H-H)

Pick **ACID + CONJUGATE BASE** or **BASE + CONJUGATE ACID**, give the Ka (or Kb) and the
two concentrations. It shows pH, pOH, the ratio [base]/[acid], and whether the ratio is in
the 0.1 to 10 range of a good buffer.

#### RATIO FOR A TARGET pH

The same two choices, the constant, and the target pH. It shows the [base]/[acid] ratio
needed, the inverse ratio, the % of each form, and whether the pH is within 1 of the pKa
(a good buffer).

*Example:* pKa 7.19 and a target pH of 6.75 (practice problem 33a) needs
[base]/[acid] = 0.3631, which is 26.64 % base form.

#### PREPARE A BUFFER (g)

Asks for the acid form's Ka, the target pH, the total concentration, the volume in litres,
and the formulas (or molar masses) of the acid form and the base form. It shows the ratio,
the moles of each form, and the grams of each.

#### ADD STRONG ACID/BASE

Pick **HA + A- BUFFER** or **B + BH+ BUFFER**, give the constant and the two concentrations,
the buffer volume (mL), whether you add OH- or H+, its concentration (M) and the volume
added (mL). It shows the initial pH, the new pH, the change in pH, and says either
`STILL A BUFFER` or `BUFFER USED UP` (one form is all gone, or there is excess strong acid or
base, which then sets the pH).

#### TITRATION pH

Pick what is in the flask: **WEAK ACID**, **WEAK BASE**, **STRONG ACID** or **STRONG BASE**.
Give the constant (for the weak ones), the flask concentration and volume (mL), the
titrant's concentration and the mL added (0 is allowed). It shows the equivalence volume
`Veq (mL)`, the pH, and which region you are in (`NOTHING ADDED YET`,
`BEFORE EQUIVALENCE`, `AT EQUIVALENCE`, `PAST EQUIVALENCE`, and for a weak acid or base also
`HALF-EQUIVALENCE: pH=pKa`).

*Example:* 25 mL of 0.1 M weak acid with Ka 1.8E-5 titrated with 0.1 M strong base: after
12.5 mL the pH is 4.745 (`HALF-EQUIVALENCE`), at 25 mL it is 8.722.

#### PICK THE BEST ACID

Give the target pH, how many acids (1 to 5), K or pK, and each acid's value. It names the
acid whose pKa is closest to the pH, the pKa, how far off it is, and the range
(pKa ± 1) it covers.

### More menu

The last item of the main menu (**MORE, QUIT ►**) opens this menu:

#### MOLAR MASS

Type a formula. It shows the molar mass and the mass percent of each element.

*Example:* `(NH4)2SO4` gives `MOLAR MASS (g/mol)=132.134`, with N 21.2 %, H 6.1 %, S 24.26 %
and O 48.43 %.

#### FORMULA SHEET

Eight topics to read: constants and units (NA, R in J and in L·atm, kB, h, c, °C to K,
L·atm to J, c of water), CH1-7, CH8 and CH10, CH12, CH13, CH14, CH15 and CH16.

#### HOW TO TYPE VALUES

A short reminder of the rules in [Typing in values](#4-typing-in-values), on the calculator.

#### QUIT

Leaves the app and deletes its temporary lists and matrices.

## 8. What it changes on your calculator

- It uses the letter variables A to Z and θ, the strings Str0 to Str9, and the matrices
  [H], [I] and [J], so values you stored there are replaced.
- It sets the mode to Normal, Float and Real.
- It makes lists whose names start with ZF. QUIT deletes them, and the matrices.

## 9. Limits

- Formulas: elements 1 to 86, nested parentheses, one hydrate dot (`*`).
- Electron configurations: atomic numbers 1 to 86 (the known exceptions are built in).
- Values from 1E-15 to 1E15, except the prompts listed under [Typing in values](#4-typing-in-values) that take any positive size.
- Up to 3 reactants and 3 products in the ICE table, and 3 reactants in the rate-law tool.
- Up to 2 reactants in the % yield tool, 2 to 5 elements in the empirical formula tool.
- Weak acid and base tools use the exact quadratic; titration and buffer tools assume the
  usual 25 °C value Kw = 1E-14.
- Answers show 4 significant figures.

## 10. Troubleshooting

| What you see | What to do |
|---|---|
| The screen doesn't change | Look for the busy indicator in the status bar and wait. If it's been more than a few seconds, press **ON**, then **1: Quit**. |
| `ERR:UNDEFINED` right after picking a menu item | One of the 31 programs is missing. Load all of them again (see [Setup](#11-setup-loading-the-app)). |
| `ERR:ARCHIVED`, or a program marked `*` in PRGM | A program is in Archive. Press **2nd**, **MEM**, **Mem Mgmt/Del**, open the programs, highlight it and press **ENTER** to move it to RAM. |
| `ERR:MEMORY` | Free some RAM: archive or delete programs you don't need. The app needs about 115 KB. |
| A message like `NOT A NUMBER` | The value you typed isn't valid. See [Typing in values](#4-typing-in-values) and type it again. |
| A formula gives a strange molar mass | In all caps, CO is read as C + O. Type cobalt as `Co`. Check the parentheses. |
| `NO ELEMENTS FOUND` | The symbol wasn't recognized. Use the one or two letter symbol or the atomic number. |
| An answer looks wrong | Check the units (kJ vs J, K vs °C, mL), the signs, and that you used the coefficients of the right equation. |

## 11. Setup: loading the app

The app is 31 files: `CHEMFIN` and 30 programs whose names start with `ZF`. Load **all 31**.

1. Install **TI Connect CE** (free from Texas Instruments) on a computer.
2. Connect the calculator with its USB cable and open the **Calculator Explorer**.
3. Drag in all 31 `.8xp` files. If asked, send them to **RAM**, not Archive. They need about
   115 KB, so archive other programs first if the calculator is short of room (**2nd**,
   **MEM**, **2: Mem Mgmt/Del**).
4. Press **PRGM** and check that `CHEMFIN` and the 30 `ZF` programs are listed.

### Quick check

Start the app and choose **CH8 AQUEOUS REACTIONS**, **MOLARITY / GRAMS**, **MOLARITY (M)**.
Type `NAOH`, `120` and `500`. It should show `M (mol/L)=6`.
