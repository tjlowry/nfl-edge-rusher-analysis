# Predicting NFL Edge Rusher Success

An R-based sports analytics study asking whether college pass-rush performance predicts NFL success for edge rushers. Built as a semester project for DS 350 (Data Wrangling & Visualization).

## Overview

Merged PFF grading data across three NFL draft classes (2018–2020), engineering per-snap pressure, hurry, and stop rates to normalize for snap count differences between college and the pros. Used `nflfastR` and `nflreadr` for player data enrichment.

**Key finding:** College pass-rush grade and pressure rate per snap are more predictive of NFL success than raw sack totals.

## Data

- `ncaa_edge_2017/2018/2019.csv` — PFF college edge rusher grades and stats
- `nfl_edge_2021/2022/2023.csv` — PFF NFL edge rusher grades and stats (3 years post-draft)

## Tech Stack

R, tidyverse, nflfastR, nflreadr, nflplotR, ggplot2, PFF data
