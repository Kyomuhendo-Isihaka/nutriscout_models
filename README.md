# NutriScout Models

A Flask-based nutrition assessment API designed to process child growth measurements and support nutrition screening using structured growth-standard datasets.

## Overview

NutriScout loads height-for-age, weight-for-age and weight-for-height reference data and uses it to support nutrition assessment workflows. The project also contains region-aware nutrition recommendations tailored to Uganda.

## Features

- Child growth and nutrition assessment workflows
- Height-for-age reference processing
- Weight-for-age reference processing
- Weight-for-height reference processing
- Gender-specific growth datasets
- Uganda region-based nutrition recommendations
- JSON API responses with Flask
- Excel-based reference dataset processing with Pandas

## Tech Stack

- **Python**
- **Flask**
- **Pandas**
- **NumPy**
- **Excel / OpenPyXL-compatible datasets**

## Project Structure

```text
nutriscout_models/
├── app.py              # Flask application and assessment logic
├── dataset.xlsx        # Growth-standard reference dataset
├── requirements.txt    # Python dependencies
├── Anemic.png          # Project asset
└── Non-Anemic.png      # Project asset
```

## Getting Started

```bash
git clone https://github.com/Kyomuhendo-Isihaka/nutriscout_models.git
cd nutriscout_models
python -m venv venv
```

Activate the virtual environment, then install the dependencies:

```bash
pip install -r requirements.txt
python app.py
```

## Why This Project Matters

NutriScout demonstrates the use of backend engineering and data processing to support practical health and nutrition workflows. It combines structured datasets, API development and locally relevant recommendation logic in a lightweight Python service.

## Developer

**Isihaka Kyomuhendo**  
Software Developer • Backend Engineer • Mobile App Developer

GitHub: [@Kyomuhendo-Isihaka](https://github.com/Kyomuhendo-Isihaka)

---

> Technology built around real-world problems.

## Nutrition API validation

Use synthetic measurements to check reference dataset boundaries, missing values and invalid units. Compare calculated outputs against independently verified reference cases. Record dataset versions and avoid using identifiable child records. Screening outputs are not a substitute for clinical assessment.
