# AI exposure and U.S. employment, 2023–2025

[Project website](https://ba777-a06-ai-employment.vercel.app/) · [Interactive dashboard](https://lookerstudio.google.com/reporting/d618ea47-221d-483e-91f7-94ed0dad4209) · [Presentation](https://docs.google.com/presentation/d/1R3Ajo6cfahX1egBubnRD06nnB9ptxT9tiCXK9JFWI_Q/preview) · [Original Colab notebook](https://colab.research.google.com/drive/19efYOodPVtuzhtIDZ-IKPi3lg5SdyoZA)

Did jobs with greater exposure to language models shrink faster? Team A06 matched employment and wage data for **667 occupations** with AI exposure scores and tracked job openings across **16 industries**. Exposure measures how closely job tasks overlap with AI capabilities. Actual use by employers remains unknown.

## What we found

- Employment grew in all three exposure groups. Occupations with moderate exposure grew fastest at 2.59%.
- High-exposure occupations had the highest average pay and the slowest nominal wage growth at 4.7%.
- Job openings fell in every industry. The average decline was 17.8% in high-exposure industries and 33.8% in low-exposure industries.

For job seekers, the industry hiring trend adds context that an occupation’s exposure score alone misses. The three-year comparison cannot establish what caused the changes.

## Explore the analysis

[Open the analysis notebook](AI-Exposure-and-Employment.ipynb) for the data dictionary, BigQuery SQL, saved result tables and interpretation. The original Colab version includes the relationship diagram and dashboard screenshots.

The queries use Google Colab and BigQuery. Several cells create or replace tables. To run them in your own environment, load the source tables described in the notebook, replace the project ID `ba777-a06-team` with your own, and authenticate in Colab. The CSV files alone cover only part of the analysis.

[Team data folder](https://drive.google.com/drive/folders/1MZ0gsAtK3-8udpyImLy_Q2RwZU_kyiP7) · [BLS job openings conversion notebook](https://colab.research.google.com/drive/13XRrKWZ_CPJTTU8WRUeu2qKvervyWwAv)

The data folder contains job openings, layoff events and federal funds rates. Use the longer rate series for comparisons with rates 12 months earlier. Google-hosted materials retain their existing access permissions.

## Team A06

Sophia Lee, Jingyu Zhang, Shihan Huang, Muntira (View) Samalapa and Tobey Fung · Boston University, BA777
