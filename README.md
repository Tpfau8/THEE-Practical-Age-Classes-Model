# THEE Practical Age Classes model
This project was conducted as part of the **Theoretical ecology practical Fall semester 2026** by Joschka Rewicki & Tobias Pfau
 ## Introduction 

The main theme of the practical was modelling Evolutionary rescue: the process by which an initially maladapted population can be rescued from extinction via advantageous mutations.  We were provided with a basic model
for simulating evolutionary rescue provided by the Bank Lab (https://banklab.github.io) Our task was to find our own research question we could ask 
and answer using the base model with our own additions.
### Research Question ### 
How does age structure influence the probability of evolutionary rescue when mutations provide stage-specific advantages?

We addressed this through two analyses<br />

Juvenile vs. adult survival: comparing whether a survival advantage in juveniles or in adults is more effective at driving evolutionary rescue.<br />

Reproduction vs. survival: comparing whether mutations that increase reproductive output versus those that increase survival rates have a greater effect on rescue probability, including an analysis along constant growth-rate (λ) isoclines. 

## How to install 
To run the analysis you need:
R and RStudio
The following R packages: ggplot2, dplyr, tidyr, patchwork
Make Sure to install these packages before using the file. 




## Repository Structure

the main file is: evolutionary-rescue-basic-discrete-time.Rmd this is the main R Markdown document containing the full model, analyses, plots, and discussion.
A knitted version evolutionary-rescue-basic-discrete-time.html is also provided

The 4 folders in our repository are 
- AI usage: this folder contains all the AI prompts that were used in this project
- Data: this folder contains the raw data in the form of csv files which is generated in the code and then used in the plots  
- Papers: this folder contains links to papers we used in our literature analysis
- plots: this folder contains the generated plots as png files.

