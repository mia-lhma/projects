[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/4Larq5Qm)

# Assignment 5 

## Purpose of the Repository
- Analyze the correlation between short-window stock returns and textual sentiment from 10-K filings.
- Compare multiple sentiment dictionaries and contextual categories to see if any specific themes (e.g., ESG) are more relevant to near-term price movements.
- Demonstrate how to tokenize, measure sentiment, and link those measures to market data.

## Run the analysis
- First, run the get_text_files_PLAYGROUND file to download the 10-K filings in 10k_files folder
- Then, go to build_sample_EXERCISES, under **Put it all together**, run the analysis

## Key Inputs 
- LM_MasterDictionaries
- ML_negative_unigram.txt, ML_positive_unigram.txt
- sp500_2022.csv
- crsp_2022_only.zip

## Key Outputs 
- analysis_sample.csv
- sentiments scatterplots
- sentiment_return_corr.csv

## Overview
This project investigates the relationship between contextual sentiment measures—namely ESG, Innovation, and Government Policy—and near-term stock returns. While these topics may be especially relevant for certain industries, the analysis did not find strong or systematic evidence linking such sentiment to immediate market reactions.

## Key Findings
**Contextual Measures**: 
- ESG, Innovation, and Government Policy signals showed low correlation with short-window returns, suggesting limited impact in the immediate timeframe.

**Industry Considerations**:
- Although these topics might be more significant in sectors like Energy (for ESG) or Technology (for Innovation), no robust, broad-based pattern emerged from the data.

**Scope of Results**:
- The study’s findings do not rule out the possibility that sentiment matters over longer horizons or under different conditions. Additional controls, larger samples, or refined text analysis methods could uncover more nuanced effects.

## Future Directions
**Longer Horizons**: Extending the return window may reveal delayed market responses to ESG, Innovation, or Government Policy signals.

**Larger Samples**: Incorporating more firms or more years could increase statistical power.

**Advanced Text Analysis**: Using more sophisticated NLP techniques might capture subtler sentiment cues that basic word counts overlook.

By expanding the dataset and applying more targeted methods, future research can better determine whether and how these contextual sentiments ultimately influence firm valuation.