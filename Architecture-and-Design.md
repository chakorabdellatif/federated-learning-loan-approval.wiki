# Architecture and Design: federated-learning-loan-approval

## 🏗️ System Overview
`federated-learning-loan-approval` is engineered for high performance, reliability, and automated quality assurance.

### Component Structure
```mermaid
graph TD
    A["Client / User Interface"] --> B["Core Engine / Service"]
    B --> C["Monitoring & Observability"]
    C --> D["Prometheus Metrics"]
    C --> E["Grafana Dashboards"]
    B --> F["Evaluation Harness"]
    F --> G["QA & Test Suite"]
```

### Key Repository Files
- `.gitignore`
- `docker-compose.yml`
- `models testing.ipynb`
- `pytest.ini`
- `README.md`
- `.github\workflows\ci_qa_monitoring.yml`
- `clients\bank_client.py`
- `clients\requirements.txt`
- `dashboards\requirements.txt`
- `dashboards\streamlit_app.py`
- `dashboards\.streamlit\config.toml`
- `data\bank1\bank1_dataset.csv`
- `data\bank2\bank2_dataset.csv`
- `data\bank3\bank3_dataset.csv`
- `data\kafka\real_time_testing_dataset.csv`
