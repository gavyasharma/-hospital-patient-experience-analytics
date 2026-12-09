# -hospital-patient-experience-analytics
AI-powered patient experience analysis of 100 synthetic nurse–doctor ward records, with Excel dashboards, LLM prompts and 5 management strategies for hospital quality improvement.
<div align="center">

# 🏥 Hospital Patient Experience Analytics

### 📊 AI-powered analysis of nurse–doctor ward conversations, with Excel dashboards, LLM prompts and management strategies

![Domain](https://img.shields.io/badge/domain-healthcare%20management-1D7874?style=for-the-badge)
![Data](https://img.shields.io/badge/data-100%20synthetic%20records-0B3C5D?style=for-the-badge)
![Dashboard](https://img.shields.io/badge/dashboard-Excel-2E9E6B?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-F2B134?style=for-the-badge)

</div>

---

## 📖 About

This project analyses **100 synthetic nurse–doctor ward conversations** captured as if by a hospital voice agent. It shows how a healthcare manager can turn raw conversation records into **insight, dashboards and action**:

- 🔍 find where patient experience breaks down
- 🧠 classify feedback with LLM prompts
- 📈 track it in an Excel dashboard
- 🎯 turn findings into management strategies

> ⚠️ **All data is fictional.** No real patients, staff or hospital records are used. Do not use it for clinical decisions.

---

## 🗂️ Repository structure

```text
hospital-patient-experience-analytics/
├── 📄 README.md
├── 📜 LICENSE
├── 🙈 .gitignore
├── 📁 data/
│   └── Hospital_100_Patients_ML_Dataset.csv      # 100 rows x 29 columns
├── 📁 dashboards/
│   ├── hospital_patient_dashboard.xlsx           # main dashboard (this dataset)
│   └── patient_feedback_dashboard.xlsx           # feedback-classification template
└── 📁 docs/
    ├── llm_prompts.md                            # ready-to-use prompts
    └── management_strategies.md                  # 5 actionable strategies
```

---

## 🧾 Dataset at a glance

| 🔢 Item | 📌 Value |
|---|---|
| Records | 100 (99 from PDF transcripts + 1 synthetic completion) |
| Columns | 29 |
| Scenarios | 20 ward situations (5 records each) |
| Departments | 9 responsible departments |
| Period | 1 Jan 2026 to 24 Dec 2026 |
| Target | `Target_Is_Negative` (1 = Negative, 0 = Neutral / operational) |
| Class balance | 55 negative, 45 neutral |

### 🧩 Column groups

| Group | Columns |
|---|---|
| 🆔 Identifiers | `Patient_ID`, `Record_ID`, `Record_Origin` |
| 🕒 Time | `Interaction_Date`, `Month_Num`, `Quarter`, `Day_of_Week`, `Is_Weekend`, `Interaction_Hour`, `Shift` |
| 🩺 Issue | `Scenario`, `Variant`, `Main_Domain`, `Sub_Category_1`, `Sub_Category_2`, `Issue_Summary_Text`, `Suggested_Follow_Up_Text` |
| 🏢 Operations | `Responsible_Department`, `Priority_Level`, `Priority_Score`, `Target_SLA_Minutes` |
| 💬 Conversation | `Nurse_Opening_Style`, `Doctor_Opening_Style`, `Dialogue_Word_Count`, `Issue_Word_Count` |
| 🚩 Flags | `Patient_Informed_Flag`, `Structured_Handover_Flag` |
| 🎯 Labels | `Patient_Experience_Signal`, `Target_Is_Negative` |

---

## 📊 Dashboard

Open `dashboards/hospital_patient_dashboard.xlsx`. Every figure is a live formula over the `Data` sheet.

- 🧮 **KPI cards:** records, negative count, % negative, high-priority count, average SLA, weekend share
- 🥧 **Charts:** experience-signal split, negative vs neutral by shift, by department, and records by month
- 📑 **Tables:** department, shift, priority, month and domain breakdowns with in-cell bars
- 🤖 **Prompt sheet:** the LLM prompt below

---

## 🔎 Key findings

| # | 💡 Finding |
|---|---|
| 1 | 🔴 **55%** of records are negative |
| 2 | 🧪 Diagnostics & Lab, Environmental Services, Pharmacy & Nursing and Food & Nutrition are **100% negative** |
| 3 | ⚖️ Medium-priority items are negative **67%** of the time, High-priority only **45%** |
| 4 | 🌅 Morning and evening shifts are **60%** negative, afternoon **40%** |
| 5 | ⏱️ Average target response time is **20.3 minutes**, up to 30 minutes in three departments |

---

## 🎯 Management strategies

See [`docs/management_strategies.md`](docs/management_strategies.md) for the full detail with data, action and KPI for each.

1. 🚨 Fix the four departments where every record is negative
2. ⚖️ Re-rank priorities by patient impact, not just clinical urgency
3. ⏱️ Tighten response-time targets that are too loose
4. 🌅 Strengthen morning and evening shifts
5. 📅 Turn the dashboard into a monthly review routine

---

## 🤖 LLM prompts

Ready-to-use prompts are in [`docs/llm_prompts.md`](docs/llm_prompts.md):

- 🧾 a full **dataset classification prompt** (role, rules, examples, output format)
- 💬 a **few-shot patient feedback classifier**

---

## ⚠️ Data limitations

Read these before building a machine-learning model:

- 🔁 **Label leakage:** every `Main_Domain` is entirely Negative or entirely Neutral, and `Target_Is_Negative` is identical to `Patient_Experience_Signal`. A model can score 100% from the domain alone, so drop `Main_Domain`, `Scenario` and `Patient_Experience_Signal` when predicting the target.
- 🧩 **Labels do not always match the text:** for example, "call bell not answered promptly" is labelled Neutral / operational.
- 🧊 **Constant columns:** `Patient_Informed_Flag` and `Structured_Handover_Flag` are always 1, and `Dialogue_Word_Count` barely varies (265 to 279).
- 🕳️ **Missing data:** `Sub_Category_2` is 90% empty.
- 📏 **Small sample:** 100 records is too few for reliable ML conclusions.

---

## 🚀 Getting started

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/hospital-patient-experience-analytics.git
cd hospital-patient-experience-analytics

# 2. Open the dashboard in Excel
#    dashboards/hospital_patient_dashboard.xlsx

# 3. (Optional) Explore the data in Python
python -c "import pandas as pd; df = pd.read_csv('data/Hospital_100_Patients_ML_Dataset.csv'); print(df.describe(include='all'))"
```

---

## 🛠️ Built with

![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Claude](https://img.shields.io/badge/LLM%20prompts-Claude-D97757?style=flat-square)

---

## 👩‍🎓 Author

**Gavya Sharma**, MBA (Healthcare Management), Chitkara University

📬 Connect on LinkedIn: *add your profile link here*

---

## 📄 License

Released under the [MIT License](LICENSE). Data is synthetic and for educational use only. 💙
