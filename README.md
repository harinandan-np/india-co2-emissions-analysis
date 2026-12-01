# India's CO2 Emissions in Context (Python)

A short Python analysis comparing India's CO2 emissions with China, the United States and the world, in total and per person, 1990 to 2025.

## Question
How have India's CO2 emissions changed compared with China, the USA and the world, and how do they look per person?

## Findings
- India emitted about 3,176 million tonnes of CO2 in 2024, around 8.2% of the world total, behind China (12,401) and the USA (4,912).
- Per person, India emitted 2.19 tonnes, less than half the world average (4.74), about 25% of China's level (8.74) and about 15% of the USA's (14.22).
- Since 2000, India's emissions more than tripled (+231%), similar to China (+239%), while the USA's fell by 18%.

## Results

![Total CO2 emissions](co2_total.png)

![CO2 emissions per person](co2_per_person.png)

| Country | CO2 2024 (million tonnes) | Per person 2024 (tonnes) | Change since 2000 |
|---|---|---|---|
| China | 12,401 | 8.74 | +239% |
| India | 3,176 | 2.19 | +231% |
| United States | 4,912 | 14.22 | -18% |
| World | 38,647 | 4.74 | +52% |

## Data
[Our World in Data CO2 and greenhouse gas emissions dataset](https://github.com/owid/co2-data), based on the Global Carbon Project, used under its open licence (CC BY). Values are annual CO2 emissions, excluding land-use change.

## Method
I loaded the dataset with pandas, selected four countries from 1990 onward, reshaped it with a pivot table, calculated 2024 values and change since 2000, and plotted the results with matplotlib. The notebook is `India_CO2_analysis.ipynb`; the summary is in `co2_summary_2024.csv`.

## Limitations
- These are production-based emissions (where CO2 is emitted), not consumption-based (which would include goods imported from other countries).
- Land-use change is excluded.
- Per-person figures are averages and hide differences within a country.
- Recent years can be revised as the source updates its data.
- This covers annual emissions only, not historical (cumulative) emissions, where the picture is different.

## Files
- `India_CO2_analysis.ipynb`: the notebook
- `co2_summary_2024.csv`: summary table
- `co2_total.png`, `co2_per_person.png`: charts

## Author
Harinandan N. P. | [LinkedIn](https://www.linkedin.com/in/harinandan4916/) | [GitHub](https://github.com/harinandan-np)
