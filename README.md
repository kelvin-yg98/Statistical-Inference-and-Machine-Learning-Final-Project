# Statistical Inference and Machine Learning Final Project
**Predicting Severe Road Accidents (ONISR BAAC Data, 2022–2025)**  
**Authors:** Kelvin Adomah-Baffour, Lokesh Chowdary — EDC Paris Business School

## Overview
This repository contains our statistical inference and machine learning project predicting severe road accidents at the accident level (`target_severe`) using four years of French BAAC crash data (2022–2025; 219,619 accidents across linked user and vehicle tables). Because missing a severe crash carries higher operational cost than a false alarm, models were evaluated using the **$F_2$-score**, achieving **0.7298** with a tuned **XGBoost** model at a **0.20** decision threshold.

## Repository Contents
- `Final_report.docx` — Full written project report (methodology, statistical tests, modeling, limitations, ethics, and contributions)
- `Road_Accidents_Defense.pptx` — Presentation slides for the project defense
- `Stats_Project.zip` — Project code, notebook/scripts, and outputs

## Notes for Grading
- Large raw datasets and heavy notebook outputs are excluded or zipped to avoid GitHub file-size and browser-rendering limits.
- Extract `Stats_Project.zip` to inspect or run the analysis code and reproduce model metrics and figures.
