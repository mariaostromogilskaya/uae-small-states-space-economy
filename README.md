# uae-small-states-space-economy
Empirical analysis of small states in the global space economy: economic diversification vs. geopolitical positioning (UAE case study, Python &amp; Econometrics).

Space Ambitions of Small States and the UAE: Economic Diversification vs. Geopolitical Positioning

Author: Mariia A. Ostromogilskaia (Financial University under the Government of the Russian Federation)

Overview

This repository contains the empirical dataset, Python analysis scripts, and visualizations accompanying the research paper "Space Ambition of Small States and the UAE: Between Economic Diversification and Geopolitical Positioning".
Using an original cross-sectional sample of 27 small states, this project quantitatively tests whether small states' entry into the space sector is driven primarily by structural economic diversification (R&D investment, high-technology exports, hydrocarbon rent reduction) or institutional and geopolitical positioning (Artemis Accords accession, national space governance).

Key Empirical Findings

1. R&D Intensity Over Aggregate Wealth: Small states with established national space agencies (space_agency = 1) allocate substantially more to R&D (1.32% of GDP on average) compared to non-spacefaring peers (0.82% of GDP), despite nearly identical average GDP per capita ($47,911 vs. $44,108).
2. Quantitative Validation of the UAE’s Hybrid Model: Unlike other hydrocarbon-dependent small economies (e.g., Qatar, Kuwait, Brunei) with low high-tech export shares (<5%), the UAE combines high oil rents (15.67% of GDP) with above-average R&D intensity (1.47% of GDP) and growing high-tech exports (8.96%), empirically confirming a state-led diversification strategy.
3. Institutional Drivers Over Structural Determinism: Linear probability model (OLS) estimates (N = 27) indicate that structural macroeconomic variables alone do not statistically determine space agency creation (p > 0.40), whereas geopolitical alignment via the Artemis Accords exhibits the strongest positive association (β = 0.390, p = 0.121).

Repository Structure

• UAE_Small_States_Space_Economy.ipynb — Google Colab / Jupyter Notebook containing data merging, summary statistics, OLS regression, and data visualization.
• space_small_states_clean.csv — Cleaned cross-sectional dataset for 27 small states combining World Bank WDI indicators (2020–2024 latest available values) with NASA Artemis Accords and UNOOSA institutional metrics.
• figure2_empirical_positioning.png — High-resolution scatter plot mapping resource dependence against high-technology export intensity.

Data Sources

• World Bank Open Data (WDI): GDP per capita (NY.GDP.PCAP.CD), Oil rents (NY.GDP.PETR.RT.ZS), High-technology exports (TX.VAL.TECH.MF.ZS), R&D expenditure (GB.XPD.RSDV.GD.ZS).
• NASA & UNOOSA: Official Artemis Accords signatory registry and national space agency status.
