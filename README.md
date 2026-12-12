# Kenya County Rainfall Analysis & Planting Advisory

## Project Summary
This project analyzes monthly rainfall data across five Kenyan counties (Nairobi, Nakuru, Kisumu, Mombasa, and Machakos) to support agricultural SMS advisories. Raw Machakos monthly rainfall entries were cleaned by imputing missing April and September values with the rounded valid mean ($68\text{ mm}$). All five counties were combined into a $5 \times 12$ NumPy array to compute annual totals, monthly means, wettest months, dry-month counts ($< 50\text{ mm}$), and peak two-month planting windows, with final outputs exported to `rainfall_summary.csv`.

## How to Run the Notebook
1. Ensure `numpy` is installed in your Python environment (`pip install -r requirements.txt`).
2. Open the notebook (`rainfall_analysis.ipynb`) in Jupyter Notebook, VS Code, or Google Colab, ensuring `rainfall_summary.csv` is saved in the project root directory.
3. Run all cells sequentially from top to bottom (**Runtime → Run all** in Google Colab, or **Run All** in Jupyter/VS Code).

## Planting Advisory
* **Nairobi, Nakuru, Kisumu, and Mombasa:** Target the **April–May** long-rains window for primary planting SMS alerts.
* **Machakos:** Target the **November–December** short-rains window alongside drought-tolerant crops and water harvesting practices.
* **Data Verification Note:** Verify the imputed April and September weather station readings for Machakos before issuing automated farmer alerts.
* 
