# Customer Churn Analysis: Drivers, Risk Profiles & Retention Strategy

An interactive **Tableau** analytics project exploring customer attrition patterns, high-risk customer segments, and revenue exposure using `customer_churn_dataset-testing-master.csv` (64,374 records)[cite: 9].

---

## 📌 Executive Summary & Key Highlights

* **Overall Churn Rate:** **47.4%** with **$15.8M** in **Revenue at Risk**[cite: 9].
* **Support & Contract Drivers:** Customers with **more than 4 support calls** and those on **monthly contracts** experience churn rates **above 50%**[cite: 9].
* **Demographic Risk:** The **56–65** age group shows the highest attrition risk at **52.7%**[cite: 9].
* **Engagement & Activity:** Lower **Usage Frequency** and **inactivity beyond 8 days** (calculated via days since last interaction) are strong indicators of account exit[cite: 9].
* **Interactive Filtering:** Cross-filtering actions link charts across views so you can slice churn, support calls, contract/subscription types, age groups, and usage bins dynamically[cite: 9].

---

## 📊 Workbook Structure

### 1. Executive Overview & Churn Drivers
* **KPI Cards:** `Total Customer` (`COUNTD([CustomerID])`), `Overall Churn Rate`, and `Revenue at Risk` (`SUM(IF [Churn] = 1 THEN [Total Spend] ELSE 0 END)`)[cite: 9].
* **Support Call vs Churn Rate:** Tracks how churn rate changes across support call counts[cite: 9].
* **Contract Length & Subscription:** Heatmap/matrix comparing churn rates across subscription types and contract lengths[cite: 9].
* **Inactivity & Last Interaction:** Tracks churn across inactivity tiers (`0-7 Days (Active)`, `8-30 Days (Moderate)`, `31-60 Days (Inactive)`, `60+ Days (Dormant)`) segmented by `Age Group` (`18-25`, `26-35`, `36-45`, `46-55`, `56-65`)[cite: 9].
* **Payment Delay Distribution:** Compares average payment delay across churn status[cite: 9].

### 2. Customer Segmentation & Risk Deep-Dive
* **Average Support Calls per Customer:** Displays `AVG([Support Calls])` dynamically filtered by dashboard actions[cite: 9].
* **Active Customer and Revenue Breakdown:** Breaks down customer count (`COUNT([CustomerID])`) and total spend (`SUM([Total Spend])`) by `Subscription Type` and `Contract Length`[cite: 9].
* **Customer Age Group:** Compares churn rates across age brackets (`18-25` through `56-65`)[cite: 9].
* **Usage Frequency:** Shows customer distribution across binned usage frequencies by churn status[cite: 9].

### 3. Storyboard: *Customer Churn Analysis: Drivers, Risk Profiles & Retention Strategy*
A 5-part narrative walking stakeholders through the headline churn and revenue risk metrics, key operational/contract drivers, high-risk age and usage/inactivity segments, and recommended retention actions[cite: 9].

---

## 🛠️ Calculated Fields & Metrics

| Metric / Field | Definition / Logic |
| :--- | :--- |
| **Total Customer** | Distinct count of `CustomerID`[cite: 9] |
| **Churn Rate** | Share of customers with `Churn = 1` out of distinct `CustomerID`[cite: 9] |
| **Revenue at Risk** | Sum of `Total Spend` for churned customers (`Churn = 1`)[cite: 9] |
| **Avg Support call** | Average `Support Calls` per customer[cite: 9] |
| **Age Group** | Buckets `Age` into `18-25`, `26-35`, `36-45`, `46-55`, and `56-65`[cite: 9] |
| **Days Since Last Interaction** | Day difference between `DATE([Last Interaction])` and the dataset's max interaction date[cite: 9] |
| **Inactivity** | Segments recency into `0-7 Days (Active)`, `8-30 Days (Moderate)`, `31-60 Days (Inactive)`, and `60+ Days (Dormant)`[cite: 9] |

---

## 📁 Repository Contents

* `*.twb` / `*.twbx` — Tableau workbook containing worksheets, dashboards, and the retention story *(tip: save as a `.twbx` packaged workbook so data extracts/images stay bundled)*[cite: 9].
* `README.md` — Project documentation and dashboard overview.
* `assets/` *(optional)* — Screenshots of **Executive Overview & Churn Drivers**, **Customer Segmentation & Risk Deep-Dive**, and key story points[cite: 9].

---

## 💡 Retention Recommendations

1. **Proactive Support Escalation:** Trigger early outreach and quality reviews for accounts reaching **3–4+ support calls** before churn crosses the 50% threshold[cite: 9].
2. **Contract & Billing Incentives:** Offer targeted incentives or annual/multi-month contract upgrades to high-risk **monthly contract** users and accounts showing payment delays[cite: 9].
3. **Re-Engagement Campaigns:** Automate check-ins and onboarding/value nudges when **Usage Frequency** drops or **inactivity passes 8 days**, with tailored outreach for older customer segments (`56–65`)[cite: 9].
