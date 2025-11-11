# 공연·콘서트 검색 대시보드 — Ticketmaster Discovery API (Password)

A password-gated Streamlit app to search **live performances** via **Ticketmaster Discovery API**.

## Secrets (required)
Create `.streamlit/secrets.toml` with:
```toml
APP_PASSWORD = "your_password"        # UI login
TICKETMASTER_KEY = "your_tm_api_key"  # optional; can also input in sidebar
```

## Run
```bash
pip install -r requirements.txt
streamlit run app.py
```
Then enter password in the sidebar and either set your API key there or in secrets.