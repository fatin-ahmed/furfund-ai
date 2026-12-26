# 🐾 FurFund AI

**What-If Sponsorship & Listing Optimizer for PetFinder.my**  
*Built solo by **MD. Fatin Ahamed** for the **PetFinder.my - AI Fur Good** Kaggle Hackathon.*

🔗 **Live Demo:** https://fatin-ahmed.github.io/furfund-ai/  
📓 **Kaggle Notebook:** https://www.kaggle.com/code/mdfatinahamed/furfund-ai-baseline-lightgbm-counterfactual  
📂 **Source Code:** https://github.com/fatin-ahmed/furfund-ai

> **Demo Notice:** This is a hackathon prototype. All payments (FPX, Touch 'n Go eWallet, Card), escrow payouts, and clinic receipts shown in the app are **simulated**. No real money, card details, or passwords are collected.

---

## Why I Built This (The Real-World Problem)

Every animal rescue wants to find loving homes quickly—but in real life, some dogs and cats wait **more than 100 days** in shelters while food and medical costs pile up.

When people see a generic *"Please donate"* button, it is hard to picture what their money actually changes. **FurFund AI** flips that around: it spots which pets face a higher risk of staying long-term and shows donors how small, practical sponsorships—like clearer photos, basic vet care, or a warmer written profile—relate to better adoption outlooks in past PetFinder.my data.

---

## How It Works (In 3 Simple Steps)

1. **Spot Higher-Risk Pets:** A lightweight machine learning model reads everyday listing details (age, pet type, photo count, vaccination/sterilization status, and short description cues) and estimates the chance that a pet may wait **100+ days** without being adopted.
2. **Test a "What-If" Boost:** Donors and rescuers can toggle practical support packs—such as a **Photo Boost (RM 15)**, a **Vet & Wellness Pack (RM 45)**, or a **Free Story Upgrade**—and watch the estimated risk score update right away.
3. **Simulated Sponsorship & Trust Checks:** In the demo, donors complete a mock checkout with basic bot checks and a 3-second cooldown. In a real rollout, funds would be held safely until verified shelters submit clinic or photo receipts.

---

## What You Can Try in the Live App

* **1. Sponsor At-Risk Pets:** Browse 12 real higher-risk sample listings from the dataset, filter by dogs or cats, sort by risk or potential shift, and open any pet's interactive sponsorship simulator (or preview the drop-in **PetFinder.my Embeddable Widget** via `PetFinder.my Embed` / `?widget=1`, and reset anytime via **Reset Demo State**).
* **2. Rescuer Listing Optimizer:** Enter details for any brand-new pet listing and see its estimated long-stay risk, local calculation speed (in milliseconds), and suggested improvements. You can also publish a test listing straight into the demo feed.
* **3. Safeguards, Costs & Model Card:** Adjust interactive sliders for monthly visitors, donor conversion, and average gift size to explore illustrative fundraising budgets alongside pure-SVG counterfactual/age-risk charts, the model's validation summary, and honest limits.

---

## Why It Runs at Near-Zero Hosting Cost

Many AI fundraising apps rely on expensive servers or paid AI APIs that small shelters cannot afford to keep running.

Instead, **FurFund AI** packs its trained LightGBM model into a tiny file (`furfund_model.json`, **273.6 KB**, **220 decision trees**, **37 simple signals**). Your browser downloads it once and runs every prediction directly on your own phone or laptop—no backend server, no GPU, and no per-request API fee.

* **Demo hosting:** Runs as static files on GitHub Pages (suitable for this free, non-commercial open-source demo). For commercial production use, the same files can move to a static CDN like Cloudflare Pages.
* **Illustrative math at 1,000 monthly visitors:** Each uncached visit downloads roughly ~0.35 MB total (~0.35 GB/month for 1,000 visitors). If 3% of visitors sponsored an average RM 30 gift (an assumption that still needs real-world pilot testing), that would be **RM 900 gross** (about **RM 873** after an illustrative ~3% payment gateway fee)—with near-zero inference cost.

---

## How Trustworthy Is the Model? (In Plain English)

The model was trained on **14,993 PetFinder.my listings** (**8,132 dogs** and **6,861 cats**). To test it fairly, listings were split so that **every validation group only contained rescuers the model had never seen before** (preventing unfair shortcuts).

### Model Comparison (Unseen Rescuers, 5-Fold Cross-Validation)

| Model | ROC-AUC *(ranking score, higher is better)* | PR-AUC *(spotting high-risk pets, higher is better)* | Brier Score *(probability accuracy, lower is better)* |
| :--- | :---: | :---: | :---: |
| Simple Baseline (Logistic Regression) | 0.7194 | 0.4882 | 0.1771 |
| **FurFund Browser Model (LightGBM — Used in App)** | **0.7591** | **0.5446** | **0.1667** |
| Heavier Server Model (LightGBM + TF-IDF Text) | 0.7527 | 0.5350 | 0.1686 |

* **Fairness check (no hidden shortcuts):** Using a standard random split inflated the score to **0.7791**. Keeping each rescuer strictly separated lowered it to **0.7591** (**0.0200** less optimism), giving a more realistic picture for new shelters.
* **Why the lighter model won:** On unseen rescuers, the zero-server browser model actually edged out the heavier text model—likely because complex word lists can overfit to specific rescuers' writing habits.
* **Notebook vs. browser match:** When comparing the Python model in Kaggle against the JavaScript version running inside the web app, the largest prediction difference was **0.00000336**—practically identical.

### Calibration Check by Group (Unseen Rescuers)

| Group | Listings | Actual Long-Stay Rate | Model's Average Estimate | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: |
| Dogs | 8,132 | 29.7% | 29.8% | 0.7686 |
| Cats | 6,861 | 26.0% | 26.1% | 0.7448 |
| Age 0–3 months | 7,952 | 18.5% | 19.2% | 0.7210 |
| Age 4–12 months | 4,259 | 38.1% | 37.6% | 0.7043 |
| Age 1–3 years | 1,824 | 42.8% | 41.7% | 0.7389 |
| Age 3+ years | 958 | 34.0% | 33.6% | 0.7583 |

*(Notice that young adults aged **1–3 years** and **4–12 months** face the highest average long-stay rates—even higher than senior pets aged 3+ years.)*

### Group "What-If" Simulation (500 Higher-Risk Sample Pets)

Starting from an average estimated risk of **58.5%**:

| Simulated Support Pack | Estimated Avg. Risk After | Change |
| :--- | :---: | :---: |
| **Photo Boost Pack** (RM 15 → 5 clear photos) | 45.7% | **−12.8 pp** |
| **Honest Story Upgrade** (Free volunteer rewrite) | 50.9% | **−7.6 pp** |
| **Vet & Wellness Pack** (RM 45 → Vaccinated, Dewormed, Sterilized) | 52.2% | **−6.3 pp** |
| **Complete Rescue Bundle** (RM 60 — all three) | 39.5% | **−19.0 pp** |

---

## Anti-Fraud & Safety Protections

* **Milestone Payout Design:** Real payouts should wait for verified clinic/photo receipts before funds leave escrow.
* **Basic Bot & Spam Controls (Active in Demo):** Includes a hidden honeypot field on the listing form, duplicate-description check, and a 3-second cooldown between simulated actions.
* **Safe Text Rendering (Active):** Custom names and descriptions are sanitized before display to help prevent script injection.
* **No Sensitive Data Stored:** The demo saves state locally in your browser (`localStorage`) and collects no bank details or passwords.

---

## Honest Limitations

* **Associations, not guarantees:** The "what-if" risk drops reflect patterns seen in past PetFinder.my listings—not proof that changing a listing will cause a specific pet to be adopted faster. A real-world pilot test would be needed to measure true donor conversion and adoption impact.
* **Simpler text & no photo vision yet:** The current model relies on bilingual English/Malay keyword cues (like `vaksin`, `manja`, `kembiri`, `friendly`, `urgent`) rather than analyzing the actual photos. Cat predictions are also slightly less sharp than dog predictions (**0.7448** vs. **0.7686** AUC), partly because many cats share similar mixed-breed labels.
* **Simulated fundraising flow:** Real payment gateways, shelter ID verification, and receipt auditing are out of scope for this static prototype.

---

## Files in This Repository

* `index.html` — Complete self-contained web app (HTML, CSS, and local JavaScript inference engine—no external libraries required).
* `furfund_model.json` — Compact exported LightGBM model (273.6 KB, 220 trees) plus 12 sample listings.
* `README.md` — Plain-language project overview.
* `LICENSE` — MIT License.

---

## Run It Locally (Optional)

If you want to run the files on your own computer instead of using the live link:

1. Download or clone this repository.
2. Open a terminal inside the folder and start a simple local server:
   ```bash
   python -m http.server 8080
   ```
3. Visit `http://localhost:8080` in your browser.  
*(Opening `index.html` directly by double-clicking may block automatic JSON loading in some browsers; if that happens, the app lets you pick `furfund_model.json` manually.)*

---

## Author & License

Built solo by **MD. Fatin Ahamed** ([GitHub](https://github.com/fatin-ahmed))  
Licensed under the **MIT License**. Independent hackathon project—not affiliated with or officially endorsed by PetFinder.my.
