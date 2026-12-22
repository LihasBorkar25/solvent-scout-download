# Solvent Scout

**Find a greener solvent for a compound you already work with.**

![The five tasks in Solvent Scout: screen solvents, recrystallize, replace a solvent, antisolvent pairs and solvent mixture. Each starts from a compound and a temperature and ends in a figure with a 90% range. The first three were tested on compounds the model had never seen; antisolvent pairs and mixtures are not validated.](docs/solvent-scout-overview.svg)

Draw a compound (or paste its SMILES) and Solvent Scout estimates how well it dissolves in 154 common solvents, next to each solvent's green score. Every answer comes with a range, so you can see how sure the model is before you spend a day at the bench.

## Download

**Windows 10 or 11 (64-bit).** Open the [latest release](../../releases/latest) and download `SolventScout-windows.zip` (about 260 MB). Unzip it first (right-click, Extract All), then open `SolventScout.exe` inside the `SolventScout` folder. Don't run it from inside the zip, because it needs the files next to it.

You need Microsoft Edge (it comes with Windows) or Google Chrome, about 500 MB of disk space and 1 GB of free memory. There is no Mac version yet.

**The first time you run it**, Windows may say "Windows protected your PC". The app is not signed with a paid certificate yet. Click **More info**, then **Run anyway**. Some antivirus programs also distrust unsigned apps; the release notes list the zip's SHA-256 checksum so you can check that your download is the one that was published.

The window opens at once with a loading page while the models load. That takes a few seconds, and up to half a minute the first time while Windows checks the new files. Close the window to quit.

**Your data stays on your computer.** The app only talks to itself. Nothing you type, draw or log is sent anywhere. Results you log under Experiments are saved in `%LOCALAPPDATA%\SolventScout`.

**To remove it,** delete the `SolventScout` folder. You can also delete `%LOCALAPPDATA%\SolventScout`.

## What you can do with it

- **Replace a solvent.** Start from the solvent in your protocol. You get greener ones that should dissolve your compound about as well. Start here if you already know what you use today.
- **Screen solvents.** Rank all 154 by predicted solubility and green score, and see the shortlist at a glance.
- **Recrystallize.** Hot and cold solubility for each solvent, and how much you should get back on cooling.
- **Antisolvent pairs.** A solvent and an antisolvent to crystallize from, with a check for azeotropes.
- **Solvent mixture.** Solubility in a blend of two to five solvents.

Every task ends in a figure with the full ranked list behind it. On Screen you can also export a CSV or print a PDF, and on Screen and Recrystallize you can log your bench result next to the prediction.

## How far to trust it

These are estimates, not measurements. Check anything you plan to rely on at the bench.

- **Solubility.** Tested on compounds the model had never seen, grouped by structural similarity. The typical error is 0.50 log10 units, about a factor of 3, and 88% of predictions land within 1 log unit (a factor of 10). The 90% ranges shown in the app held up: 90% of measured values fell inside them.
- **Recrystallization.** Tested the same way: the predicted recovery on cooling is off by about 11 percentage points.
- **Antisolvent pairs, mixtures and azeotropes are not validated against measurements.** The training data holds no mixture measurements to test against, so treat these as a starting point for experiments. The app says so wherever they appear.
- **The green score is not a biocompatibility score.** It is the GSK solvent guide, which rates waste, environment, health and safety. If the solvent will touch cells, check its tolerance for your cell line separately.

Known weak spots: very poorly soluble compounds (below about 10<sup>-5</sup> mole fraction), water for hydrophobic drugs (it comes out too soluble), and compounds whose melting point is unknown. Without a measured melting point the model has to estimate it, with a typical error of about 35 K, so enter yours when you have it.

## How it works

Solubility is split in two parts: `ln x = ln x_ideal − ln γ`. The ideal part comes from physics (the melting point and heat of fusion). The rest, how far the real solution departs from ideal, is learned by five XGBoost models from BigSolDB v2.2, which holds 115,141 measurements for 1,427 compounds. The five models disagree a little on every compound, and that spread becomes the range you see.

## Terms for this preview

- It is shared for your own evaluation.
- Please do not copy it onward, modify it, or try to extract or reverse-engineer its models, data or code.
- The app checks its own files every time it starts and will not run if they were changed or damaged.
- It is provided as is, without warranty of any kind.

Found a bug, or something confusing? Please open an issue on this page's **Issues** tab and say what you tried.

## Credits

- Solubility data: BigSolDB v2.2, CC BY 4.0. Krasnov et al., *Scientific Data* 2025, doi:[10.1038/s41597-025-05559-8](https://doi.org/10.1038/s41597-025-05559-8).
- Green scores: GSK solvent sustainability guide, Alder et al., *Green Chemistry* 2016, 18, 3879.
- Solvent properties (Hansen parameters, dielectric constants, refractive indices, dipole moments): public tables as shipped in the `chemicals` package.
- Built with RDKit, XGBoost, FastAPI, NumPy, pandas, SciPy and the JSME structure editor (BSD licence). Fonts: Archivo and Chivo Mono (SIL Open Font License). These components keep their own licences.

Copyright (c) Lihas Borkar. All rights reserved.
