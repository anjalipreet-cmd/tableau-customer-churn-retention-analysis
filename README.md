# Customer Churn Analysis: Drivers, Risk Profiles & Retention Strategy

An interactive **Tableau** analytics project examining customer attrition drivers, high-risk segments, and revenue exposure across **64,374 customers**[cite: 10].

---

## 📌 Key Findings from the Visuals

* **Headline Metrics:** **64,374** total customers, **47.37%** overall churn rate, and **$15,836,117** (~$15.8M) in revenue at risk[cite: 10].
* **Support Call Spike:** Churn stays between **22.9% and 24.8%** for **0–3** support calls, rises to **31.8%** at **4** support calls, and jumps sharply above **60%** from **5 to 10** support calls (peaking at **61.8%** at 7 calls, with **60.5%–61.0%** across 5, 6, 8, 9, and 10 calls)[cite: 10].
* **Contract Length & Subscription:** Across every plan (**Basic**, **Standard**, **Premium**), **Monthly** contracts have the highest churn (**52.1%** Basic, **51.9%** Standard, **50.9%** Premium), followed by **Annual** (**47.1%** Basic, **45.9%** Standard, **45.6%** Premium) and **Quarterly** (**45.4%** Basic, **44.1%** Standard, **42.7%** Premium)[cite: 10].
* **Age Group Risk:** Churn increases in older age brackets—**44.9%** (18–25), **44.2%** (26–35), **44.6%** (36–45), **49.4%** (46–55), and **52.7%** (56–65)[cite: 11].
* **Inactivity & Last Interaction:** Comparing `0-7 Days (Active)` and `8-30 Days (Moderate)`, churn remains highest for **56–65** (**53.7%** to **52.3%**) and **46–55** (**49.5%**), while **18–25** shifts from **43.1%** to **45.6%** and **26–35** sits around **44.5%**[cite: 10].
* **Payment Delay Impact:** Average payment delay is **22.335** for churned customers (`Churn = 1`) compared to **12.453** for non-churned customers (`Churn = 0`)[cite: 10].
* **Usage Frequency & Segmentation:** Customer counts across usage frequency bins (`0` through `28`) and subscription/contract combinations show distinct volume and revenue patterns alongside an overall average of **5.401** support calls per customer in the segmentation view[cite: 11].

---

## 📊 Dashboard & Story Structure

### 1. Executive Overview & Churn Drivers
* **KPI Summary:** `64,374` Total Customer, `47.37%` Overall Churn Rate, and `$15,836,117` Revenue at Risk[cite: 10].
* **Support Call vs Churn Rate:** Column chart comparing churn rates across `0` to `10` support calls[cite: 10].
* **Contract Length & Subscription:** Cross-tab matrix of churn rates across `Basic`, `Premium`, and `Standard` subscriptions by `Annual`, `Monthly`, and `Quarterly` contract lengths[cite: 10].
* **Inactivity & Last Interaction:** Line comparison of churn rate across inactivity buckets (`0-7 Days (Active)` and `8-30 Days (Moderate)`) by age group (`18-25` to `56-65`)[cite: 10].
* **Payment Delay Distribution:** Bar comparison of average payment delay (`12.453` vs. `22.335`) by churn status[cite: 10].

### 2. Customer Segmentation & Risk Deep-Dive
* **Average Support Calls per Customer:** Highlight metric (`5.401`)[cite: 11].
* **Customer Age Group:** Horizontal bar chart of churn rates across `18-25` (`44.9%`), `26-35` (`44.2%`), `36-45` (`44.6%`), `46-55` (`49.4%`), and `56-65` (`52.7%`)[cite: 11].
* **Active Customer and Revenue Breakdown:** Detailed table of revenue and customer counts across `Basic`, `Premium`, and `Standard` plans by `Annual`, `Monthly`, and `Quarterly` contracts[cite: 11].
* **Usage Frequency (`Usage Frequency (bin)`):** Stacked bar chart of `Count of Customer ID` across usage bins `0, 3, 6, 8, 11, 14, 17, 20, 23, 25, 28` split by `Churn` (`0` and `1`)[cite: 11].

### 3. Tableau Story: *Customer Churn Analysis: Drivers, Risk Profiles & Retention Strategy*
Presents the executive snapshot (`47.4%` churn & `$15.8M` revenue at risk), key drivers (support calls > 4, monthly contracts, `56-65` age group, usage frequency and inactivity beyond 8 days), and strategic retention actions[cite: 12].

---

## 💡 Recommended Retention Actions

* **Flag High-Support Accounts Early:** Trigger proactive outreach and service reviews when customers reach **4+ support calls**, before churn jumps above **60%** at 5+ calls[cite: 10].
* **Promote Longer-Term Contracts:** Encourage upgrades from **Monthly** contracts (50.9%–52.1% churn) to **Quarterly** or **Annual** plans, and monitor accounts with elevated payment delays (avg. **22.335** among churned users)[cite: 10].
* **Target Older & Low-Activity Cohorts:** Prioritize retention touchpoints for the **56–65** (**52.7%**) and **46–55** (**49.4%**) segments, as well as customers showing lower usage frequency or rising inactivity[cite: 10, 11].
