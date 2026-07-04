<div align="center">

# Iranian NIMA & SANA Official Exchange Rates
### Multi-Tier FX Regime Data for Sanctions, Capital Control & Political Economy Research

[![Kaggle](https://img.shields.io/badge/Platform-Kaggle-blue?logo=kaggle)]()
[![Economics](https://img.shields.io/badge/Field-Political_Economy-8e44ad)]()
[![Files](https://img.shields.io/badge/Files-71_Official_Rates-c0392b)]()
![Date](https://img.shields.io/badge/date-2026--07--04-blue)

*Uncovering the mechanics of Iran's complex, multi-tier foreign exchange system: NIMA & SANA.*

</div>

## 📖 1. Executive Summary & Market Context
Sanctioned and developing economies frequently develop complex, multi-tier foreign exchange regimes to manage forex scarcity, prioritize essential imports, and combat black-market formation. Iran represents one of the most intricate case studies of this phenomenon globally.

This dataset provides a meticulous, daily historical record of Iran's two primary official FX tiers:
1.  **NIMA (نیمایی):** A floating, electronic platform designed for exporters to repatriate foreign currency and for importers of essential goods to access FX at a rate closer to the free market, yet still regulated by the Central Bank.
2.  **SANA (سنا):** The official, centrally-planned baseline rates announced daily by the Central Bank of Iran (CBI), used for government accounting and authorized non-commercial transactions.

For economists, political scientists, and international relations researchers, this data is crucial for modeling black-market premiums, assessing the efficacy of capital controls, and studying the microeconomics of states under severe economic sanctions.

---

## 🗂️ 2. Dataset Architecture & Exhaustive File Inventory

The dataset aggregates two distinct directories that were historically siloed, providing both Buy and Sell perspectives for over 20 currencies.

### A. The NIMA System (`nima/` & `نرخ-ارز-نیمایی/`)
NIMA acts as a semi-free market bridge. The split across two folders represents different historical regulatory phases or data collection methodologies.
*   **Primary Pairs (nima/):** `nima_buy_usd.json`, `nima_sell_usd.json`, `nima_buy_eur.json`, `nima_sell_eur.json`, `nima_buy_gbp.json`, `nima_sell_gbp.json`, `nima_buy_aed.json`, `nima_sell_aed.json`, `nima_buy_cad.json`, `nima_buy_try.json`.
*   **Extended Pairs (نرخ-ارز-نیمایی/):** Expands coverage to Asian and emerging currencies critical for Iran's non-Western trade corridors: `nima_buy_aud.json`, `nima_buy_chf.json`, `nima_buy_cny.json`, `nima_buy_inr.json`, `nima_buy_iqd.json`, `nima_buy_jpy.json`, `nima_buy_krw.json`, `nima_sell_rub.json`, `nima_sell_sek.json`, etc.

### B. The SANA System (`sana/`)
SANA represents the "floor" price set by the government. 
*   **Standard Buy/Sell Rates:** Covers 20+ currencies including `sana_buy_usd.json`, `sana_sell_usd.json`, `sana_buy_eur.json`, `sana_sell_eur.json`, `sana_buy_aed.json`, `sana_buy_cny.json`, `sana_buy_try.json`.
*   **"Real" Rates (Crucial):** Files like `sana_real_buy_usd.json`, `sana_real_sell_usd.json`, `sana_real_buy_eur.json`, `sana_real_sell_eur.json`. These strip out standard banking commissions to reveal the *true* baseline valuation assigned by the Central Bank, which is vital for pure macro-economic modeling.

---

## 🧬 3. Deep Data Schema & Ingestion Logic

The data maintains the universal JSON schema. Because this dataset is heavily used for econometrics, calculating the **Bid-Ask Spread** within the NIMA and SANA systems is a critical first step in data preparation.

### 🛠️ Advanced Python Ingestion & Spread Analysis
```python
import json
import pandas as pd
import re

class IranianFXIngestor:
    @staticmethod
    def load_fx_data(filepath: str) -> pd.DataFrame:
        with open(filepath, 'r', encoding='utf-8') as f:
            raw = json.load(f)
            
        df = pd.DataFrame(raw['data'], columns=[
            'Open', 'Low', 'High', 'Close', 'Abs_Change', 'Pct_Change', 'Gregorian_Date', 'Jalali_Date'
        ])
        
        for col in ['Open', 'Low', 'High', 'Close', 'Abs_Change']:
            df[col] = pd.to_numeric(df[col].astype(str).str.replace(',', ''), errors='coerce')
            
        df['Pct_Change'] = pd.to_numeric(
            df['Pct_Change'].astype(str).str.replace(r'<[^>]+>', '', regex=True).str.replace('%', ''),
            errors='coerce'
        )
        df['Gregorian_Date'] = pd.to_datetime(df['Gregorian_Date'])
        return df.set_index('Gregorian_Date')

    @staticmethod
    def calculate_system_spread(buy_filepath: str, sell_filepath: str) -> pd.DataFrame:
        """Calculates the institutional friction within the NIMA/SANA systems."""
        buy_df = IranianFXIngestor.load_fx_data(buy_filepath)
        sell_df = IranianFXIngestor.load_fx_data(sell_filepath)
        
        spread_df = pd.DataFrame(index=buy_df.index)
        spread_df['Buy_Rate'] = buy_df['Close']
        spread_df['Sell_Rate'] = sell_df['Close']
        spread_df['System_Spread'] = sell_df['Close'] - buy_df['Close']
        spread_df['Spread_Pct'] = (spread_df['System_Spread'] / spread_df['Buy_Rate']) * 100
        return spread_df

# Example: Analyze the USD spread within the NIMA system
# nima_usd_spread = IranianFXIngestor.calculate_system_spread('nima/nima_buy_usd.json', 'nima/nima_sell_usd.json')
```

---

## 🔬 4. Advanced Quantitative & Scientific Applications

### A. Black Market Premium (Sanctions Premium) Calculation
This is the holy grail of sanctioned-economy research. By cross-referencing this dataset with the free-market `currency/` dataset, you can calculate the daily **Sanctions Premium**:
*Formula:* `((Free Market Rate - SANA Rate) / SANA Rate) * 100`
You can build a time-series model to show how this premium expands during geopolitical escalations and contracts during periods of diplomatic detente.

### B. Policy Impact Analysis (Difference-in-Differences - DiD)
When the Central Bank of Iran announces a new FX policy (e.g., unifying the rate, or changing NIMA allocation rules), you can use econometric **Difference-in-Differences (DiD)** models. You can compare the treated group (currencies heavily affected by the policy, like USD/EUR) against a control group (less affected currencies) to isolate the true causal effect of the government's intervention.

### C. FX Reserve Depletion & Import Cover Modeling
By analyzing the volume and rate divergence in NIMA export proceeds (how much exporters are willing to bring back) versus SANA rates, economists can create proxy models to estimate the Central Bank's actual foreign currency inflows, effectively reverse-engineering the state of national FX reserves without relying on opaque official government statements.

---

## 📚 5. Rigorous Academic Citation

**BibTeX Format:**
```bibtex
@misc{amani_2024_nima_sana,
  author       = {Mohammadreza Amani},
  title        = {Iranian NIMA and SANA Official Exchange Rates},
  year         = {2024},
  publisher    = {Kaggle},
  url          = {https://www.kaggle.com/datasets/mohammadrezaamani/iranian-nima-sana-official-exchange-rates},
  note         = {Features multi-tier FX data, SANA real rates, and NIMA export/import corridors.}
}
```
**APA Format:**
> Amani, M. (2024). *Iranian NIMA and SANA Official Exchange Rates* [Data set]. Kaggle. https://www.kaggle.com/datasets/mohammadrezaamani/iranian-nima-sana-official-exchange-rates

**MLA Format:**
> Amani, Mohammadreza. "Iranian NIMA and SANA Official Exchange Rates." *Kaggle*, 2024, www.kaggle.com/datasets/mohammadrezaamani/iranian-nima-sana-official-exchange-rates.

---

## 👤 6. Author & Contact
**Mohammadreza Amani**  
🔗 [GitHub Profile](https://github.com/MohammadrezaAmani)  
✉️ [more.amani@yahoo.com](mailto:more.amani@yahoo.com)

---
<div align="center">

**⚖️ Disclaimer:** *This dataset is provided for educational, research, and algorithmic backtesting purposes only. While every effort has been made to ensure data quality and consistency, no guarantee is made regarding its completeness or accuracy. This dataset does not constitute financial, investment, or trading advice.*

<br>

**🙏 Acknowledgements:** *The documentation for this project was prepared with the assistance of **Zhipu AI - GLM-4.7**. AI was used to improve the writing, structure, and readability of the documentation, while the dataset, data collection, processing, validation, and maintenance were carried out by the author.*

<br>

*If this dataset saves you hours of data collection or proves useful in your research or projects, please consider giving it an ⭐ on GitHub and an ⬆️ **Upvote** on Kaggle. Your support helps keep the dataset actively maintained and regularly updated.*

</div>