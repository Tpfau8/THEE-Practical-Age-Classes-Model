# Evolutionary Rescue in an Age-Structured Population

This project was conducted as part of the **Theoretical Ecology Practical (Fall Semester 2026)** by **Joschka Rewicki & Tobias Pfau**.

## Introduction

The main theme of the practical was modeling **evolutionary rescue**: the process by which an initially maladapted population avoids extinction via advantageous mutations. Starting from a basic discrete-time evolutionary rescue model provided by the Bank Lab (<https://banklab.github.io>), we formulated and investigated our own research question:

> **How does age structure influence the probability of evolutionary rescue when mutations provide stage-specific advantages in survival and/or reproduction?**

To answer this question, we extended the model to include juvenile and adult life stages and simulated population trajectories across stage-specific survival and reproduction parameter sweeps.

## Requirements & How to Run

1. Install **R** and **RStudio**.
2. Open RStudio and install the required R packages:
   ```r
   install.packages(c("ggplot2", "dplyr", "tidyr"))
   ```
3. Set your working directory to the root folder of this repository (or open the project directly in RStudio so relative paths to `Data/` and `Plots/` resolve properly).
4. Open `Evolutionary Rescue with Age-Classes.Rmd` and click **Knit** (or run all chunks) to generate the HTML report.
   * *Note:* The two computationally intensive parameter-sweep chunks are set to `eval=FALSE` so the document knits quickly using the pre-computed summary tables in `Data/`. To re-run the full stochastic simulations from scratch, run those chunks manually in RStudio.

## Repository Structure

* `Evolutionary Rescue with Age-Classes.Rmd`: Main R Markdown report containing the model description, annotated simulation and analysis code, figures, discussion, and author/AI usage statements.
* `Evolutionary-Rescue-with-Age-Classes.html`: Knitted HTML version of the final report.
* `Age Structures Presentation`: Slides from our lab presentation on the project.
* `AI usage/`: Contains documents of all AI prompts used during the project.
* `Data/`: Contains pre-computed simulation summary tables (`surv_sweep_summary.csv` and `r_vs_s_summary.csv`) loaded by the `.Rmd` file to generate the results figures.
* `Papers/`: Contains PDFs of the scientific literature cited in the report.
* `Plots/`: Contains the life-cycle diagram (`life_cycle_sketch.png`) used in the Methods section.