# Supply Chain Insights Dashboard

An interactive Streamlit dashboard for the supply chain dataset — revenue,
costs, lead times, shipping, defect rates, suppliers, routes, and more.
Built with **DuckDB (SQL)** for aggregation, **pandas** for grouping, and
**Plotly** for charts, styled to match a dark, gradient-header look.

## Files
- `app.py` — the dashboard
- `supply_chain_data.csv` — the dataset (must sit next to `app.py`)
- `requirements.txt` — Python dependencies

## Run locally
```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```
Then open the local URL Streamlit prints (usually http://localhost:8501).

## Deploy on Streamlit Community Cloud
1. Push this folder to a public GitHub repo — keep `app.py` and
   `supply_chain_data.csv` in the same directory.
2. Go to https://share.streamlit.io, sign in with GitHub, click
   **"New app"**.
3. Pick the repo/branch and set **Main file path** to `app.py`.
4. Click **Deploy**. Streamlit Cloud installs `requirements.txt`
   automatically and gives you a `<your-app>.streamlit.app` URL.

## What's in the dashboard
- **Sidebar filters** — Product Type, Location, Transport Mode.
- **KPI row** — Total Revenue, Total Orders, Stock Turnover Rate, Total
  Products Sold (via a DuckDB SQL query).
- **Revenue by Product Type**, Costs by Inspection Results, Costs by
  Supplier.
- **Costs vs Revenue scatter**, Orders by Transport Mode (sunburst),
  Price vs Manufacturing Costs with profit-margin annotations.
- **Average Defect Rates**, Cost Efficiency by Supplier (SQL), Average
  Lead Time by Product Type.
- **Transportation Routes frequency**, Shipping Costs by Carrier,
  Production by Location (treemap).
- **Shipping Times distribution** (violin), Cost/Revenue correlation
  heatmap, Supplier Performance radar chart.
