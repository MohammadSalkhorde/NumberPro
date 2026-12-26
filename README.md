<div align="center">

<img src="./banner.svg" alt="NumberPro" width="100%">

![Python](https://img.shields.io/badge/Python-1e293b?style=for-the-badge) ![Django](https://img.shields.io/badge/Django-1e293b?style=for-the-badge) ![MySQL](https://img.shields.io/badge/MySQL-1e293b?style=for-the-badge) ![NumberLand API](https://img.shields.io/badge/NumberLand%20API-1e293b?style=for-the-badge)

</div>

## Overview

A panel for resellers to browse services and request virtual numbers through the NumberLand API.

## Features

- Lists available services from the API
- Requests numbers and follows verification codes
- Django authentication for the admin
- Persian right-to-left interface
- Secrets read from environment variables

## Screenshots

<img src="./assets/demo.png" alt="NumberPro screenshot" width="100%">

## Quick start

```bash
git clone https://github.com/MohammadSalkhorde/NumberPro.git
cd NumberPro
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cd VisualNumber
python manage.py migrate
python manage.py runserver
```

## Configuration

Copy `VisualNumber/.env.example` to `.env` and fill in:

| Variable | Purpose |
| --- | --- |
| `SECRET_KEY` | Django secret key |
| `DEBUG` | True for local development |
| `DB_NAME` | MySQL database name |
| `DB_USER` | MySQL user |
| `DB_PASSWORD` | MySQL password |
| `DB_HOST` | MySQL host |
| `DB_PORT` | MySQL port |
| `API_KEY` | NumberLand API key |

## License

Released under the [MIT License](./LICENSE).

---

<div align="center">

Built by [**Mohammad Salkhorde**](https://github.com/MohammadSalkhorde), Python Backend Developer

[LinkedIn](https://www.linkedin.com/in/mohammad-salkhorde/) | [Email](mailto:m.salkhorde444@gmail.com)

</div>
