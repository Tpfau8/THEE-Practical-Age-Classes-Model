
# THEE Practical Age Classes model
This project was conducted as part of the **Theoretical ecology practical Fall semester 2026** by Joschka Rewicki & Tobias Pfau

## Introduction 

The main theme of the practical was modelling Evolutionary rescue: the process by which an initially maladapted population can be rescued from extinction via advantageous mutations.  We were provided with a basic model
for simulating evolutionary rescue provided by the Bank Lab (https://banklab.github.io) Our task was to find our own research question we could ask 
and answer using the base model with our own additions. 

We investigated how juvenile and adult life stages affect the probability of evolutionary rescue when mutations improve stage-specific survival or adult reproduction.


## Requirements & How to Run 
1. Install **R** and **RStudio**.
2. Install the required R packages:
   ```r
   install.packages(c("ggplot2", "dplyr", "tidyr"))
   ```


## Repository Structure

the main file is: Evolutionary Rescue with Age-Classes.Rmd this is the main R Markdown document containing the full model, analyses, plots, and discussion.
A knitted version Evolutionary Rescue with Age-Classes.html is also provided

The 4 folders in our repository are 
- AI usage: this folder contains all the AI prompts that were used in this project
- Data: this folder contains the already generated data in the form of csv files. They are loaded in the .Rmd-file to generate the plots
- Papers: this folder contains PDFs of Papers that were used in the report
- Plots: this folder contains a sketch of our life-cycles which is used in our report