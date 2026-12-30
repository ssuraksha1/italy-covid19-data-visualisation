# Exercise 7 — Testing Different Visualization Tools and Libraries

## 1. Objective

The objective of this exercise was to test different visualization libraries and tools using the COVID-19 dataset for Italy (2020–2023). The aim was to compare their capabilities, explore different chart types and identify their advantages and limitations for communicating the findings of the project.

## 2. Hand-Drawn Visualization Sketches

Before finalising the digital visualisations, I prepared four hand-drawn sketches based on the secondary research questions of my project.

The sketches covered:

1. **RQ1 — Evolution of COVID-19 cases:** A time-series line chart showing new cases and smoothed new cases.
2. **RQ2 — Changes in COVID-19 mortality:** A time-series line chart showing new deaths and smoothed new deaths.
3. **RQ3 — Hospitalisations and ICU occupancy:** Two vertically aligned line charts showing hospital and ICU patients.
4. **RQ4 — Vaccination coverage and booster uptake:** A multi-line chart comparing people vaccinated, fully vaccinated and total boosters per hundred people.

The sketches helped establish the proposed chart types, axes, labels, legends and overall layouts. They also provided a reference for evaluating the digital visualisations.

The original sketches are available in `Visualizations/`.

## 3. Tools Tested

### 3.1 Matplotlib

Matplotlib was used to create the main project charts:

- Monthly COVID-19 cases.
- Monthly COVID-19 deaths.
- Hospital and ICU pressure.
- Vaccination progress.

It provided detailed control over chart design, formatting, axes, titles and labels.

### 3.2 Seaborn

Seaborn was tested using the same monthly dataset to create alternative visualisations:

- Monthly COVID-19 cases.
- Monthly COVID-19 deaths.
- Correlation heatmap of cases, deaths, hospital patients and ICU patients.
- Vaccination progress.

Seaborn was particularly useful for statistical visualisation and creating the correlation heatmap.

### 3.3 LibreOffice Calc

LibreOffice Calc was used to create spreadsheet-based charts:

- Monthly COVID-19 cases and deaths, with secondary Y-axes.
- Hospital and ICU patients, using a combination chart.
- Vaccination progress.

It provided an interactive approach to chart creation and formatting.

## 4. Comparison of Tools

Matplotlib provided detailed control over chart design and formatting, making it suitable for the main project visualisations.

Seaborn offered convenient statistical visualisations and simplified the creation of the correlation heatmap. It also allowed alternative visual representations of the same indicators.

LibreOffice Calc provided interactive spreadsheet-based chart creation and an alternative way to explore and present the monthly data.

Matplotlib and Seaborn are Python visualisation libraries, whereas LibreOffice Calc is a separate spreadsheet application.

Testing these tools helped me understand their different capabilities and evaluate which approaches were most appropriate for the project.

## 5. Evaluation and Selection of Visualisations

The visualisation experiments were evaluated based on readability, suitability for the research questions, clarity of the indicators and the amount of information communicated.

Matplotlib was selected for the main time-series charts because it offered flexibility in chart design and formatting.

Seaborn was used for the correlation heatmap because it provided a convenient way to explore relationships between selected indicators.

LibreOffice Calc was used to test spreadsheet-based chart creation and compare its output with the Python visualisations.

Alternative charts that communicated substantially the same information were not selected as separate final figures to avoid unnecessary repetition.


## 6. Conclusion

Testing different visualisation tools demonstrated that the same dataset can be explored through different visualisation approaches.

Matplotlib was used for the main project charts, Seaborn for alternative visualisations and correlation analysis, and LibreOffice Calc for spreadsheet-based chart creation.

The hand-drawn sketches helped document the proposed visual designs, while the digital experiments allowed me to compare different implementations.

Each tool offered different advantages. The comparison helped identify suitable approaches for communicating the project's findings clearly and effectively.

## 8. Evidence and Files

The following files and directories contain the materials produced during this exercise:

## 7. Evidence and Files

- **Python notebook:** `code/Italy_COVID19_Data_Visualization.ipynb`
- **Matplotlib charts:** `visualisations/`
- **Seaborn charts:** `visualisations/`
- **LibreOffice workbook:** `visualisations/Italy_COVID_Visualisations.ods`
- **Hand-drawn sketches:** `visualisations/`

These materials provide evidence of the sketching, experimentation, comparison and evaluation activities completed during Exercise 7.
