CADD-Pipeline: Automated Virtual Screening & Analysis
This repository contains a two-part workflow designed for high-throughput molecular docking and lead prioritization in precision oncology.
Overview
The pipeline bridges the gap between raw chemical libraries and actionable biological insights:
High-Throughput Docking (Bash): Automates GNINA docking for 25,000+ compounds with optimized resource management, error handling, and data extraction.
Statistical Analysis (Python): Processes docking outputs using pandas and seaborn to visualize binding affinity distributions and identify the top 5% of candidate leads.
Technical Stack
Shell Scripting: Workflow automation, Linux environment management, and awk/zgrep data parsing.
Python: Data transformation and statistical visualization.
CADD Tools: GNINA (Molecular Docking), RDKit (Cheminformatics).
Sample Output
The Python suite generates a distribution plot (docking_distribution.png) that applies a threshold to identify statistically significant binding affinities, facilitating rapid lead prioritization.
