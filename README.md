# Cheap-Eggs

An experimental project for tracking and comparing egg prices using
publicly accessible supermarket APIs.

## Why Eggs? 

Eggs are used as a case study because they:
- Come in many brands and package sizes
- Nutritional contents do not vary significantly across brands
- Have frequent price variations and promotions
- Require normalization (e.g. price per egg) for fair comparison


## Overview

This repository documents experiments with various supermarket APIs to
fetch egg pricing data and compare options to identify the cheapest
available products.

The APIs explored include:
- FairPrice API *(currently integrated)*
- Cold Storage API *(planned)*
- Giant API *(planned)*
- Sheng Siong API *(planned)*
- More to be added in future updates

## Features

1. Monitor egg prices from multiple supermarket providers  *(currently FairPrice only)*
2. Compare prices across different egg brands and package sizes
3. Identify the cheapest available egg options based on extracted data

## Dependencies

```bash
pip install -r requirements.txt
```

## Future Plans
- Compare accuracy between category-based and search-based APIs
- Do More than just EGGS!