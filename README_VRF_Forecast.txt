VRF Forecast Automation - Single-file version

The Python script contains the Toshiba and Carrier December 2026 forecast templates internally.
You only need to upload the common pending-order .xlsx workbook in the web app.

Windows setup:
1. Install Python 3.10 or newer.
2. Open Command Prompt in the folder containing the files.
3. Run: py -m pip install -r requirements.txt
4. Run: py -m streamlit run VRF_Forecast_Automation.py
5. Open the local URL shown in the terminal (normally http://localhost:8501).

Forecast rules built into the app:
- Order No -> SD number
- Customer Name -> Project name
- EMP1_NM -> Employee name
- Success rate -> 100%
- Creation Order Date -> Finalization month
- Expected delivery -> one calendar month after finalization
- Material -> SAP code
- OrderQty -> quantity, summed for repeated material codes within each SD

Only the pending-order workbook is uploaded. Both forecast templates are embedded in the Python script.
The built-in templates are the December 2026 Toshiba and Carrier formats supplied for this project.
Review unmatched material codes and warnings before official circulation.
