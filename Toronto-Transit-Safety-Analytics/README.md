# Toronto Transit Safety Analytics

An interactive geospatial analytics and risk assessment application developed for the TPS × RBAC Winter 2026 Case Competition.

## Project Overview

This project explores historical crime patterns around Toronto public transit stops by integrating Toronto Police Service Major Crime Indicators, TTC General Transit Feed Specification (GTFS) data, and City of Toronto event information.

The application is designed to support exploratory analysis, relative risk assessment, and evidence-informed public safety planning through an interactive Streamlit dashboard.

## Business Objectives

- Identify spatial and temporal patterns in reported crime.
- Assess historical incident intensity and severity around transit stops.
- Compare reported crime patterns on event days and regular days.
- Provide interactive analytical tools for exploring transit safety trends.

## Technical Stack

Python | Pandas | NumPy | Streamlit | Folium | Altair | Jupyter Notebook

## Key Features

- Multi-source data integration and preprocessing
- Geospatial nearest-stop matching
- Configurable distance and time filters
- Weighted relative risk scoring
- Interactive maps and analytical dashboards
- Event-day versus regular-day comparisons
- Downloadable analytical datasets

## Risk Scoring Framework

The baseline risk score combines normalized incident intensity and severity using configurable weights.

The default configuration assigns 70% weight to intensity and 30% to severity.

The score is designed for relative exploratory comparison rather than prediction of future crime or individual safety.

## Data Sources

- Toronto Police Service — Major Crime Indicators
- Toronto Transit Commission — GTFS data
- City of Toronto — Festivals and Events data

## Limitations and Future Improvements

- Incorporate transit ridership and exposure-adjusted metrics.
- Include zero-incident days in daily average calculations.
- Evaluate the sensitivity of risk scores to weighting assumptions.
- Account for geographic proximity to event locations.
- Improve reproducibility through automated validation and testing.

## Running the Application

Install the required dependencies and prepare the input datasets.

`streamlit run app_streamlit.py`

## Acknowledgements

Developed as a collaborative academic case competition project during the Master of Management Analytics program at the University of Toronto.

This project is an academic prototype and does not represent an official operational system or endorsement by the Toronto Police Service or TTC.
