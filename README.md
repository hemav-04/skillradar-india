# 📡 SkillRadar India
### What do IT companies actually hire freshers for? A data analytics project on 1,000 real job postings.

**[▶ Try the live app](https://hemav-04.github.io/skillradar-india/)** &nbsp;|&nbsp; **[📊 View the full analysis](https://hemav-04.github.io/skillradar-india/skill%20radar%20data%20analysis%20and%20results%20jupyter.html)** &nbsp;|&nbsp; **[📁 Dataset](SRCD_Final.csv)**

---

## 💡 The problem
Thousands of freshers in India don't know which skills to learn first, which roles pay more, or what employers really ask for. Advice usually comes from opinions on social media, not data.

## ✅ What I built
I analysed **1,000 fresher IT job postings (Jan 2024 – Mar 2026)** and built **SkillRadar**, a web app where a fresher:
1. picks a target role and city,
2. selects the skills they already have,
3. instantly sees a **match score**, the **missing skills** ranked by demand, and an **expected salary range**.

## 🔑 Key findings

| Finding | Result |
|---|---|
| Most demanded skill | **SQL** (67% of postings), then Java (37%) and Python (33%) |
| Average advertised fresher salary | **6.05 LPA** |
| Highest-paying roles | Cloud / Tech Support (6.75 LPA) and Junior Data Scientist (6.67 LPA) |
| City effect on salary | Statistically significant but small (Bangalore 5.62 to Hyderabad 6.22 LPA) |
| Skills linked to higher pay | **AWS** (about +1.2 LPA) and **Machine Learning** (about +1.2 LPA) |
| Salary prediction model | Error of **0.68 LPA** vs 0.98 LPA for a simple average (31% better) |
| Skill demand over 27 months | Stable, with no significant trend |

**Advice for freshers from the data:** learn SQL first, then add the skills of your target role, and pick a role-focused skill set instead of collecting unrelated tools.

## 🛠️ Skills demonstrated
- **Data cleaning and preparation:** pandas, NumPy, date and salary handling, skill extraction from text
- **Statistics:** chi-square test, ANOVA, Kruskal-Wallis, Levene test, Pearson and Spearman correlation, multiple regression
- **Machine learning:** linear regression with train-test split, K-Means clustering with silhouette score, association rules (lift), cosine-similarity recommender
- **Visualisation:** matplotlib, seaborn, heatmaps, box plots, Pareto charts
- **Web development:** interactive app in HTML, CSS and JavaScript
- **Tools:** Python, Jupyter Notebook, Git and GitHub

## 📂 What's in this repository

| File | Description |
|---|---|
| `index.html` | The SkillRadar web app (runs in any browser) |
| `SRCD_Final.csv` | Dataset of 1,000 fresher IT job postings |
| `skill radar data analysis and results jupyter.html` | Full analysis with code, tables and charts |

## ⚙️ How the recommender works
1. Each role gets a **skill profile**: the % of its postings that ask for each skill.
2. Your skills are compared with that profile using **cosine similarity** to give the match score.
3. Skills you lack are **ranked by how often employers ask for them** in that role.

## ⚠️ Limitations (honest notes)
- Salaries are **advertised midpoints**, not confirmed offers.
- 30.7% of postings do not disclose salary.
- Results describe this sample of postings, not the whole Indian job market.
- The web app has not yet been tested with real candidates.

## 🚀 Future work
Cross-validation, Random Forest and XGBoost models, more postings, and testing the recommender with real candidate profiles.

## 👩‍💻 About me
**Hemameena V**, M.Sc. Business Statistics, VIT Vellore
Project guide: Dr. Jitendra Kumar, School of Advanced Sciences, VIT Vellore

📫 **Let's connect:** [GitHub](https://github.com/hemav-04) · add your LinkedIn link here · add your email here

*Open to data analyst and data science opportunities.*
