# Bitcoin Market Data Analyzer

An interactive Python project for analyzing historical Bitcoin (BTCUSDT) market data and exploring monthly market behavior through data analysis and visualization.

This repository is a public showcase of the project. The original source code and raw market data are maintained in a separate private repository.

## Project Overview

Bitcoin Market Data Analyzer processes historical hourly BTCUSDT candlestick data and generates statistical insights into market behavior.

The project focuses on analyzing price movements, trading volume, candle characteristics, and market intensity across different months.

## Key Features

- Analysis of historical BTCUSDT hourly market data
- Monthly market statistics and comparisons
- Candlestick intensity calculation
- Identification of high-intensity and low-intensity candles
- Bullish, bearish, and neutral candle analysis
- Price movement and trading volume analysis
- Interactive dashboard for exploring analysis results

## Interactive Dashboard

The project includes a graphical dashboard with:

- Key performance indicators (KPIs)
- Interactive data visualizations
- Monthly comparison table
- Month filtering
- Refresh functionality
- Sortable table columns

## Candle Intensity Analysis

The project calculates candle intensity using two components:

- Range Percentage
- Volume Percentage

The intensity formula is:

`Intensity = (0.7 × Range Percentage) + (0.3 × Volume Percentage)`

Candles are classified as:

- **High Intensity:** Intensity greater than 100
- **Low Intensity:** Intensity less than or equal to 100

## Technologies

- Python
- CSV
- Matplotlib
- Tkinter
- Git & GitHub
- Pytest

## Dashboard Screenshots

### Dashboard Overview

![Dashboard Overview](Screenshot1.png)

### Dashboard Analysis

![Dashboard Analysis](Screenshot2.png)

## Project Structure

This public repository contains presentation materials only.

```text
market-data-analyzer-showcase/
│
├── Screenshot1.png
├── Screenshot2.png
└── README.md
```

The complete source code and original datasets are kept in a separate private repository.

## Project Purpose

This project demonstrates practical Python programming skills, data processing, statistical analysis, data visualization, and the development of an interactive desktop dashboard.

## Copyright

© 2026 mahsakarimi-AI. All rights reserved.

The source code and project materials are presented for portfolio and demonstration purposes. No permission is granted to copy, modify, distribute, or commercially use the original project materials without authorization.
