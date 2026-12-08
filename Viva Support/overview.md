# ⚡ EcoGrid AI Lab Project — Complete Code & Viva Guide

**📘 সহজ বাংলা ব্যাখ্যা | 📂 File-by-File | 🧩 Cell-by-Cell | 🎯 Viva Preparation**

> 💡 এই নোটটি এমনভাবে সাজানো হয়েছে যেন code-এর প্রতিটি line মুখস্থ না করেও বোঝা যায়—**কী করা হয়েছে, কেন করা হয়েছে এবং কীভাবে কাজ করে।**

---

## 📑 সূচিপত্র

- [🌍 Project-এর সম্পূর্ণ ধারণা](#overview)
- [🧹 FILE 1 — Data Preparation](#file1) · [🎯 Viva](#viva1)
- [🧩 FILE 2 — Clustering](#file2) · [🎯 Viva](#viva2)
- [📈 FILE 3 — AI Load Forecasting](#file3) · [🎯 Viva](#viva3)
- [🧠 FILE 4 — Fuzzy Expert System](#file4) · [🎯 Viva](#viva4)
- [🚀 Final Quick Revision](#revision)

---

<a id="overview"></a>

# 🌍 Project-এর সম্পূর্ণ ধারণা

**EcoGrid** হলো একটি **smart electricity management project**। এটি electricity usage data বিশ্লেষণ করে, usage pattern খুঁজে বের করে, ভবিষ্যতের load predict করে এবং battery ও appliance management-এর জন্য smart decision দেয়।

## 📂 চারটি ফাইলের কাজ এক নজরে

| File | কী করা হয়েছে | কেন করা হয়েছে |
|---|---|---|
| 🧹 **File 1: Data Preparation** | Raw electricity data clean করে hourly data ও নতুন features তৈরি | পরবর্তী ML model-এর জন্য usable data তৈরি |
| 🧩 **File 2: Clustering** | K-Means দিয়ে electricity usage-কে ৪টি category-তে ভাগ | কোন ধরনের electricity usage হচ্ছে তা বোঝা |
| 📈 **File 3: AI Load Forecasting** | ৫টি model দিয়ে next-hour electricity load predict ও compare | ভবিষ্যতের electricity demand আগে থেকে জানা |
| 🧠 **File 4: Fuzzy Expert System** | Load, battery, solar ও tariff দেখে battery এবং appliance-এর decision | electricity smartভাবে manage করা |

## 🔄 পুরো Project Flow

> **📥 Raw Data → 🧹 Data Preparation → 🧩 Usage Clustering → 📈 Load Forecasting → 🧠 Fuzzy Decision → 📊 Dashboard**

---

<a id="file1"></a>

# 🧹 FILE 1 — Electricity Data Preparation & Feature Engineering

## 📋 File Overview: এখানে কী করা হয়েছে?

এই ফাইলে raw electricity consumption dataset সংগ্রহ করে **clean ও process** করা হয়েছে। Dataset-এ **minute-level** electricity usage data ছিল। সেটিকে **hourly data**-তে convert করা হয়েছে।

এরপর সময় সম্পর্কিত feature, previous-hour load, rolling average, simulated solar generation এবং electricity tariff category তৈরি করা হয়েছে।

> ❓ **কেন করা হয়েছে?**<br>
> Raw data সরাসরি machine learning model-এ ব্যবহার করার উপযোগী ছিল না। **Missing value, minute-level data এবং প্রয়োজনীয় feature-এর অভাব** ছিল। তাই data clean করে **model-ready dataset** তৈরি করা হয়েছে।

## 🔍 Cell-by-Cell Explanation

### 🔹 Cell 1 — Google Drive Setup ও Folder তৈরি

**⚙️ এই cell-এ কী হয়েছে?**
- Google Drive connect করা হয়েছে।
- Project-এর main folder নির্ধারণ করা হয়েছে।
- Data, model এবং graph রাখার জন্য আলাদা directory তৈরি করা হয়েছে।

> 🗣️ **সহজভাবে:** Project-এর সব file যেন নির্দিষ্ট জায়গায় save থাকে, সেই setup করা হয়েছে।

**🔑 Important terms**
- `drive.mount()` — Colab-এর সঙ্গে Google Drive connect করে।
- `os` — folder ও file path নিয়ে কাজ করে।
- `os.path.join()` — folder ও filename মিলিয়ে path তৈরি করে।
- `os.makedirs()` — folder তৈরি করে; `exist_ok=True` থাকলে folder আগে থেকে থাকলেও error দেয় না।

---

### 🔹 Cell 2 — Dataset Download ও Load

**⚙️ এই cell-এ কী হয়েছে?**
- প্রয়োজনীয় library import করা হয়েছে।
- KaggleHub দিয়ে **UCI electricity consumption dataset** download করা হয়েছে।
- Dataset-এর text file খুঁজে বের করা হয়েছে।
- Pandas দিয়ে dataset load করা হয়েছে।
- Dataset-এর shape এবং missing value দেখা হয়েছে।

> 🗣️ **সহজভাবে:** Electricity-এর original data download করে Python-এ আনা হয়েছে এবং data-তে কী আছে তা পরীক্ষা করা হয়েছে।

**🔑 Important terms**
- **Dataset:** যে data নিয়ে analysis বা model training করা হয়।
- **Pandas:** Table আকারের data load, clean ও analyse করার Python library।
- `pd.read_csv()` — CSV বা delimiter-separated file load করে।
- `sep=';'` — data-র column-গুলো semicolon দিয়ে আলাদা করা।
- `na_values=['?']` — `?`-কে missing value হিসেবে চিহ্নিত করা।
- `df.shape` — কয়টি row ও column আছে তা দেখায়।
- `isnull().sum()` — প্রতিটি column-এ কত missing value আছে তা গুনে।

---

### 🔹 Cell 3 — DateTime তৈরি, Missing Value Handling ও Hourly Conversion

**⚙️ এই cell-এ কী হয়েছে?**
- Date ও Time একসঙ্গে করে **DateTime** তৈরি করা হয়েছে।
- DateTime-কে index করা হয়েছে।
- Electricity-এর numerical column-গুলো numeric type-এ convert করা হয়েছে।
- Missing value **interpolate** এবং fill করা হয়েছে।
- Minute-level data-কে **hourly data**-তে convert করা হয়েছে।
- Power-related value-এর **average** এবং sub-metering energy-এর **sum** নেওয়া হয়েছে।
- Missing row বাদ দেওয়া হয়েছে।

> 🗣️ **সহজভাবে:** Minute-by-minute data clean করে প্রতি ঘণ্টার electricity usage তৈরি করা হয়েছে।

**🔑 Important terms**
- **DateTime:** Date ও time-কে একসঙ্গে প্রকাশ করে।
- **Index:** DataFrame-এর row চেনার label। DateTime index হলে time অনুযায়ী data process করা সহজ হয়।
- **Numeric conversion:** Text হিসেবে থাকা number-কে আসল number-এ convert করা।
- **Missing value:** যে জায়গায় data নেই।
- **Interpolation:** আগের ও পরের value দেখে মাঝের missing value অনুমান করে পূরণ করা।
- `ffill()` — আগের valid value দিয়ে missing value পূরণ।
- `bfill()` — পরের valid value দিয়ে missing value পূরণ।
- **Resampling:** Time interval পরিবর্তন করা; এখানে minute থেকে hour।
- `mean()` — average বের করে।
- `sum()` — মোট যোগফল বের করে।

> ⚠️ **মনে রাখবে:** Power-এর average এবং hourly energy-এর total এক জিনিস নয়। Code-এ power-related columns-এর **mean** এবং sub-metering values-এর **sum** ব্যবহার করা হয়েছে।

---

### 🔹 Cell 4 — Feature Engineering

**⚙️ এই cell-এ কী হয়েছে?**
- **Hour, DayOfWeek, IsWeekend এবং Month** তৈরি করা হয়েছে।
- আগের ১ ঘণ্টা ও ২৪ ঘণ্টার usage রাখার জন্য **lag feature** তৈরি করা হয়েছে।
- ২৪ ঘণ্টার **rolling average** তৈরি করা হয়েছে।
- Solar generation-এর **simulated data** তৈরি করা হয়েছে।
- সময় অনুযায়ী **Peak, Off-Peak ও Normal** tariff category দেওয়া হয়েছে।
- Final cleaned dataset save করা হয়েছে।

> 🗣️ **সহজভাবে:** Model যেন electricity usage-এর সময়, আগের usage এবং solar/tariff condition বুঝতে পারে, সে জন্য নতুন column তৈরি করা হয়েছে।

**🔑 Important terms**
- **Feature:** Model-কে দেওয়া input information।
- **Feature Engineering:** Existing data থেকে useful নতুন feature তৈরি করা।
- **Hour:** দিনের কোন ঘণ্টা তা বোঝায়।
- **DayOfWeek:** সপ্তাহের কোন দিন তা বোঝায়।
- **IsWeekend:** Weekend কি না বোঝায়।
- **Lag_1h:** আগের এক ঘণ্টার usage।
- **Lag_24h:** আগের ২৪ ঘণ্টার usage।
- **Rolling Mean 24h:** আগের ২৪ ঘণ্টার average usage।
- ☀️ **Solar Simulation:** বাস্তব solar measurement না থাকলে নির্দিষ্ট নিয়ম ও random variation দিয়ে simulated solar value তৈরি করা।
- 💰 **Tariff:** Electricity-এর price category।
- 🔴 **Peak:** বেশি দামের সময়।
- 🟢 **Off-Peak:** কম দামের সময়।
- 🟡 **Normal:** সাধারণ tariff সময়।

---

### 🔹 Cell 5 — Data Visualization

**⚙️ এই cell-এ কী হয়েছে?**
- Hour অনুযায়ী average electricity consumption ও solar generation-এর graph তৈরি করা হয়েছে।
- বিভিন্ন appliance-এর energy usage graph করা হয়েছে।
- Graph image হিসেবে save করা হয়েছে।

> 🗣️ **সহজভাবে:** Data-র pattern চোখে দেখে বোঝার জন্য graph তৈরি করা হয়েছে।

**🔑 Important terms**
- **Matplotlib:** Python-এ graph তৈরির library।
- **Visualization:** Data-কে graph বা chart দিয়ে উপস্থাপন করা।
- **GroupBy:** নির্দিষ্ট category অনুযায়ী data group করা।
- **Mean:** Group-এর average বের করা।

---

<a id="viva1"></a>

## 🎯 File 1 — Important Viva Topics (Sequence অনুযায়ী)

**❓ 1. Why do we preprocess data?**<br>
✅ Raw data-তে missing value, incorrect format বা unnecessary information থাকতে পারে। Model-এর জন্য data প্রস্তুত করতে preprocessing করা হয়।

**❓ 2. Why convert minute-level data into hourly data?**<br>
✅ Hourly data ব্যবহার করলে electricity consumption-এর hourly pattern বোঝা এবং forecasting করা সহজ হয়।

**❓ 3. What is interpolation?**<br>
✅ Interpolation uses **nearby known values** to estimate missing values.

**❓ 4. What is resampling?**<br>
✅ Resampling changes the **time frequency** of data, such as converting minute-level data into hourly data.

**❓ 5. What is Feature Engineering?**<br>
✅ Feature Engineering means **creating useful input features** from existing data to improve analysis or model performance.

**❓ 6. What is a Lag Feature?**<br>
✅ A lag feature stores a **previous time-step value**. For example, Lag_1h stores the previous hour's load.

**❓ 7. What is Rolling Mean?**<br>
✅ Rolling Mean calculates the **average over a moving time window**, such as the previous 24 hours.

**❓ 8. Why add Hour and Weekend features?**<br>
✅ Electricity usage may change based on **time of day** and **weekday/weekend patterns**.

**❓ 9. Why simulate solar generation?**<br>
✅ Solar generation is included to test how **renewable energy** can support the smart energy management system.

**❓ 10. What is the difference between Peak and Off-Peak tariff?**<br>
✅ Peak tariff is the **high-price** period, while Off-Peak tariff is the **low-price** period.

---

<a id="file2"></a>

# 🧩 FILE 2 — Electricity Usage Clustering

## 📋 File Overview: এখানে কী করা হয়েছে?

এই ফাইলে **K-Means Clustering** ব্যবহার করে electricity usage-কে **চারটি group** বা category-তে ভাগ করা হয়েছে।

**চারটি category:**
1. 🟢 Low / Idle Load
2. 🟡 Moderate Domestic
3. 🟠 Heavy AC & Heater Load
4. 🔴 Extreme Multi-Appliance Surge

> ❓ **কেন করা হয়েছে?**<br>
> শুধু মোট electricity consumption জানলেই যথেষ্ট নয়। **Usage-এর ধরনও জানা দরকার।** যেমন normal household usage, heavy AC/heater usage অথবা unusually high usage। Clustering-এর মাধ্যমে একই ধরনের usage pattern-গুলোকে এক group-এ রাখা হয়েছে।

## 🔍 Cell-by-Cell Explanation

### 🔹 Cell 1 — Drive Setup ও Cluster Dataset Load

**⚙️ এই cell-এ কী হয়েছে?**
- Google Drive connect করা হয়েছে।
- Project-এর data, model ও plot folder নির্ধারণ করা হয়েছে।
- **File 1 থেকে তৈরি hourly cleaned CSV** load করা হয়েছে।

> 🗣️ **সহজভাবে:** আগের file-এর clean data এনে clustering-এর কাজ শুরু করা হয়েছে।

**🔑 Important terms**
- `pd.read_csv()` — CSV file load করে।
- `index_col='Datetime'` — Datetime column-কে index বানায়।
- `parse_dates=True` — index-কে date/time format হিসেবে পড়তে সাহায্য করে।

---

### 🔹 Cell 2 — Feature Selection ও Feature Scaling

**⚙️ এই cell-এ কী হয়েছে?**
- Clustering-এর জন্য **চারটি feature** নির্বাচন করা হয়েছে:
  - `Global_active_power`
  - `Kitchen_kWh`
  - `Laundry_kWh`
  - `AC_Heater_kWh`
- `StandardScaler` দিয়ে feature scaling করা হয়েছে।

> 🗣️ **সহজভাবে:** Electricity usage বোঝানোর জন্য দরকারি চারটি column নেওয়া হয়েছে এবং একই scale-এ আনা হয়েছে।

**🔑 Important terms**
- **Feature Selection:** Model-এর জন্য প্রয়োজনীয় input column বেছে নেওয়া।
- **StandardScaler:** প্রতিটি feature-কে standard scale-এ রূপান্তর করে।
- **Mean:** Average value।
- **Standard Deviation:** Data কতটা ছড়িয়ে আছে তার পরিমাপ।

**🧮 StandardScaler-এর formula:**

```text
z = (x - mean) / standard deviation
```

**এখানে:**
- `x` = original value
- `mean` = feature-এর average
- `standard deviation` = feature-এর spread
- `z` = scaled value

> ❓ **কেন scaling দরকার?**<br>
> একটি feature-এর value অনেক বড় এবং অন্যটির value ছোট হলে distance-based K-Means **বড় scale-এর feature দ্বারা বেশি প্রভাবিত** হতে পারে। Scaling এই সমস্যা কমায়।

---

### 🔹 Cell 3 — Best K নির্বাচন: Elbow ও Silhouette

**⚙️ এই cell-এ কী হয়েছে?**
- **K=2 থেকে K=7** পর্যন্ত বিভিন্ন cluster সংখ্যা পরীক্ষা করা হয়েছে।
- প্রতিটি K-এর জন্য K-Means চালানো হয়েছে।
- **Inertia** এবং **Silhouette Score** হিসাব করা হয়েছে।
- Elbow ও Silhouette graph তৈরি করা হয়েছে।

> 🗣️ **সহজভাবে:** Data-কে কয়টি group-এ ভাগ করলে ভালো হবে, তা যাচাই করা হয়েছে।

**🔑 Important terms**
- **K-Means:** Unsupervised Machine Learning algorithm, যা similar data points-কে একই cluster-এ রাখে।
- **K:** কতটি cluster তৈরি হবে।
- **Centroid:** একটি cluster-এর কেন্দ্র বা representative point।
- **Inertia:** Data point থেকে নিজের cluster centroid পর্যন্ত squared distance-এর মোট যোগফল। কম হলে cluster-এর ভেতরের points তুলনামূলক কাছাকাছি।
- **Elbow Method:** K বাড়ালে inertia কমে। যে জায়গায় কমার হার উল্লেখযোগ্যভাবে ধীর হয়, সেটি সম্ভাব্য K নির্দেশ করে।
- **Silhouette Score:** একটি point নিজের cluster-এর সঙ্গে কতটা ভালোভাবে মিলে এবং অন্য cluster থেকে কতটা আলাদা তা বোঝায়। সাধারণত score যত বেশি, separation তত ভালো।
- **Unsupervised Learning:** যেখানে আগে থেকে labelled answer দেওয়া থাকে না; algorithm নিজেই pattern খুঁজে নেয়।

---

### 🔹 Cell 4 — Final K-Means Clustering ও Usage Persona

**⚙️ এই cell-এ কী হয়েছে?**
- **K=4** দিয়ে final K-Means model train করা হয়েছে।
- প্রতিটি row-এর জন্য `Cluster_ID` তৈরি হয়েছে।
- প্রতিটি cluster-এর average usage profile বের করা হয়েছে।
- Average load অনুযায়ী cluster-গুলোকে **Low থেকে Extreme** পর্যন্ত label দেওয়া হয়েছে।
- `Usage_Persona` column তৈরি করা হয়েছে।
- Cluster distribution দেখা হয়েছে।

> 🗣️ **সহজভাবে:** চারটি group তৈরি করে প্রতিটি group-কে মানুষের বোঝার মতো নাম দেওয়া হয়েছে।

**🔑 Important terms**
- **Cluster_ID:** Algorithm-এর দেওয়া cluster number।
- **Usage Persona:** Cluster-এর অর্থ বোঝাতে দেওয়া descriptive label।
- **Cluster Profile:** একটি cluster-এর average usage pattern।
- **Cluster Distribution:** কোন cluster-এ কত data point আছে।

> ⚠️ **মনে রাখবে:** K-Means **নিজে Low বা Heavy নাম দেয় না**; এটি শুধু cluster number দেয়। Average load দেখে code-এ descriptive label map করা হয়েছে।

---

### 🔹 Cell 5 — PCA Visualization ও Model Save

**⚙️ এই cell-এ কী হয়েছে?**
- **PCA** দিয়ে চারটি feature-কে দুইটি principal component-এ রূপান্তর করা হয়েছে।
- Cluster-গুলো scatter plot-এ দেখানো হয়েছে।
- Visualization-এর জন্য সর্বোচ্চ **5000 row** sample করা হয়েছে।
- Scaler, K-Means model ও label map joblib দিয়ে save করা হয়েছে।
- Cluster-সহ dataset CSV হিসেবে save করা হয়েছে।

> 🗣️ **সহজভাবে:** চার dimension-এর clustering result-কে দুই dimension-এর graph-এ দেখানো হয়েছে এবং ভবিষ্যতে ব্যবহারের জন্য model save করা হয়েছে।

**🔑 Important terms**
- **PCA (Principal Component Analysis):** অনেক feature-এর information যতটা সম্ভব ধরে রেখে কম dimension-এ data প্রকাশ করার technique।
- **Dimensionality Reduction:** Feature-এর সংখ্যা কমানো।
- **Scatter Plot:** Data points-কে graph-এ বিন্দু হিসেবে দেখানো।
- **Sampling:** বড় dataset থেকে কিছু row বেছে নেওয়া।
- **Joblib:** Python model বা object file হিসেবে save/load করার library।
- **Pickle file (`.pkl`):** Python object সংরক্ষণের file format।
- **Model Persistence:** Train করা model ভবিষ্যতে আবার ব্যবহার করার জন্য save রাখা।

---

<a id="viva2"></a>

## 🎯 File 2 — Important Viva Topics (Sequence অনুযায়ী)

**❓ 1. What is Clustering?**<br>
✅ Clustering is an **unsupervised learning** technique that groups similar data points together.

**❓ 2. Why did you use clustering in EcoGrid?**<br>
✅ To classify **electricity consumption patterns** into different usage categories.

**❓ 3. What is K-Means?**<br>
✅ K-Means is an unsupervised algorithm that divides data into **K clusters** based on similarity and distance from cluster centroids.

**❓ 4. What is a centroid?**<br>
✅ A centroid is the **center point** representing a cluster.

**❓ 5. Why did you use StandardScaler?**<br>
✅ To bring features to a **comparable scale** so that large-valued features do not dominate distance calculations.

**❓ 6. What is the StandardScaler formula?**<br>
✅ `(x - mean) / standard deviation`.

**❓ 7. What is Inertia?**<br>
✅ It is the **sum of squared distances** between data points and their assigned cluster centroids. Lower inertia means tighter clusters.

**❓ 8. What is the Elbow Method?**<br>
✅ It helps select a suitable number of clusters by observing where the **decrease in inertia starts slowing down**.

**❓ 9. What is Silhouette Score?**<br>
✅ It measures how **well-separated and well-matched** the clusters are. A higher score is generally better.

**❓ 10. Why did you choose K=4?**<br>
✅ The **Elbow and Silhouette analysis** was used to evaluate different K values, and four clusters were selected for the project.

**❓ 11. What is PCA?**<br>
✅ PCA is a **dimensionality reduction** technique that transforms features into fewer principal components while retaining as much variation as possible.

**❓ 12. Why use PCA after clustering?**<br>
✅ To **visualize** multi-feature clusters in a two-dimensional graph.

**❓ 13. Why save the scaler and K-Means model?**<br>
✅ So that new data can be scaled using the **same scaler** and assigned to clusters using the **trained model**.

---

<a id="file3"></a>

# 📈 FILE 3 — AI Load Forecasting

## 📋 File Overview: এখানে কী করা হয়েছে?

এই ফাইলে আগের clustering dataset ব্যবহার করে **আগামী এক ঘণ্টার electricity load predict** করার model তৈরি ও compare করা হয়েছে।

**মোট পাঁচটি model:**
1. 🌲 Random Forest
2. 🧠 ANN (MLP)
3. 🔁 LSTM
4. 📉 ARIMA
5. 🗓️ SARIMA

> ❓ **কেন করা হয়েছে?**<br>
> আগামী ঘণ্টায় electricity demand কত হতে পারে তা আগে থেকে জানলে **battery charging/discharging এবং load management**-এর সিদ্ধান্ত নেওয়া সহজ হয়। তাই একাধিক model train করে তাদের performance compare করা হয়েছে।

> 🚨 **গুরুত্বপূর্ণ:** এই code-এর target হলো `Next_Hour_Load`, অর্থাৎ **next one-hour load**। Project-এর অন্য অংশে 1–24 hour selection থাকলেও এখানে দেখানো training code এক ঘণ্টা ahead prediction তৈরি করছে।

## 🔍 Cell-by-Cell Explanation

### 🔹 Cell 1 — Data Load, Target তৈরি, Train-Test Split ও Scaling

**⚙️ এই cell-এ কী হয়েছে?**
- Google Drive ও প্রয়োজনীয় library setup করা হয়েছে।
- Clustered dataset load করা হয়েছে।
- `shift(-1)` দিয়ে পরের ঘণ্টার load-কে **target** বানানো হয়েছে।
- **14টি input feature** নির্বাচন করা হয়েছে।
- X ও y তৈরি করা হয়েছে।
- সময়ের ক্রম বজায় রেখে **80% training এবং 20% testing** data করা হয়েছে।
- `MinMaxScaler` দিয়ে feature scaling করা হয়েছে।
- Scaler ও feature list save করা হয়েছে।

> 🗣️ **সহজভাবে:** Model-কে অতীতের তথ্য দিয়ে পরের ঘণ্টার electricity load predict করতে শেখানোর জন্য data প্রস্তুত করা হয়েছে।

**🔑 Important terms**
- **Target:** Model যে value predict করতে শিখবে।
- **Feature:** Prediction করার জন্য input information।
- `shift(-1)` — পরের row-এর value বর্তমান row-এর পাশে আনে।
- **X:** Input features।
- **y:** Target value।
- **Train-Test Split:** Training data দিয়ে model শেখানো এবং test data দিয়ে performance পরীক্ষা করা।
- **Chronological Split:** Time-series data-তে পুরোনো data training-এ এবং পরের data testing-এ রাখা।
- **MinMaxScaler:** Feature-কে সাধারণত 0 থেকে 1 range-এ scale করে।
- **Data Leakage:** Test বা future data-এর information training process-এ ঢুকে গিয়ে evaluation-কে unfair করে দেওয়া।

> ❓ **কেন chronological split?**<br>
> কারণ **future data দিয়ে past predict করা উচিত নয়।** তাই আগের সময়ের data দিয়ে train এবং পরের সময়ের data দিয়ে test করা হয়েছে।

> ❓ **কেন scaler শুধু training data-তে fit?**<br>
> যাতে test data-এর information training-এর scaling parameters-এ ঢুকে না পড়ে। Test data-তে একই trained scaler দিয়ে **শুধু transform** করা হয়।

---

### 🔹 Cell 2 — Sequence তৈরি ও Evaluation Function

**⚙️ এই cell-এ কী হয়েছে?**
- MAE, MSE ও R² evaluation metric import করা হয়েছে।
- `LOOKBACK=24` সেট করা হয়েছে।
- `create_sequences()` function তৈরি করা হয়েছে।
- LSTM-এর জন্য আগের **24 ঘণ্টার data** দিয়ে sequence তৈরি করা হয়েছে।
- Random Forest ও ANN-এর test data-কে একই test period-এ align করা হয়েছে।
- `evaluate_model()` function দিয়ে MAE, RMSE ও R² calculate করা হয়েছে।

> 🗣️ **সহজভাবে:** LSTM যেন আগের ২৪ ঘণ্টার pattern দেখে prediction করতে পারে, সে জন্য data-কে sequence আকারে সাজানো হয়েছে। একই সঙ্গে model-এর ভুল মাপার function তৈরি হয়েছে।

**🔑 Important terms**
- **Sequence:** নির্দিষ্ট সময়ের ধারাবাহিক data।
- **Lookback:** Prediction-এর আগে কত সময়ের data দেখা হবে।
- **LOOKBACK=24:** আগের 24 ঘণ্টার data ব্যবহার।
- **Sliding Window:** এক ঘণ্টা করে সামনে এগিয়ে নতুন 24-hour sequence তৈরি করা।
- 📏 **MAE:** Actual ও predicted value-এর absolute error-এর average; **কম হলে ভালো**।
- 📏 **MSE:** Squared error-এর average; বড় error-কে বেশি penalty দেয়।
- 📏 **RMSE:** MSE-এর square root; target-এর একই unit-এ error প্রকাশ করে।
- 📏 **R² Score:** Model target-এর variation কতটা explain করতে পারছে তার measure; **1 হলে perfect fit**, 0 হলে mean prediction-এর সমান baseline performance, negative হলে সেই baseline-এর চেয়েও খারাপ হতে পারে।

**📌 Sequence-এর উদাহরণ:**

```text
Hour 1–24 → Hour 25 predict
Hour 2–25 → Hour 26 predict
Hour 3–26 → Hour 27 predict
```

`X_train_seq`-এর shape সাধারণত `(samples, 24, 14)` অর্থাৎ:
- কতগুলো sequence,
- প্রতিটি sequence-এ 24টি hour,
- প্রতি hour-এ 14টি feature।

> ❓ **কেন test-এর প্রথম 24 row বাদ?**<br>
> LSTM-এর প্রথম prediction তৈরি করতে **24 ঘণ্টার lookback** দরকার। তাই Random Forest ও ANN-কে একই aligned test rows-এ evaluate করা হয়েছে।

---

### 🔹 Cell 3 — Random Forest ও ANN Training

**⚙️ এই cell-এ কী হয়েছে?**
- **Random Forest Regressor** তৈরি ও train করা হয়েছে।
- Test data-তে prediction করে evaluate করা হয়েছে।
- Random Forest model save করা হয়েছে।
- **ANN/MLP neural network** তৈরি করা হয়েছে।
- Dense layer, Dropout ও ReLU ব্যবহার করা হয়েছে।
- Adam optimizer এবং MSE loss দিয়ে model compile করা হয়েছে।
- EarlyStopping দিয়ে training control করা হয়েছে।
- ANN prediction, evaluation ও save করা হয়েছে।

> 🗣️ **সহজভাবে:** প্রথমে Random Forest এবং পরে ANN train করে next-hour load predict করা হয়েছে।

**🔑 Important terms**

**🌲 Random Forest**
- **অনেকগুলো Decision Tree** একসঙ্গে কাজ করে prediction দেয়।
- `n_estimators=100` — 100টি tree।
- `max_depth=12` — প্রতিটি tree-এর সর্বোচ্চ depth 12।
- `random_state=42` — একই setup-এ reproducible result পেতে সাহায্য করে।
- `n_jobs=-1` — available CPU cores ব্যবহার করে।
- `.fit()` — model train করে।
- `.predict()` — prediction তৈরি করে।

**🧠 ANN / MLP**
- **ANN:** Artificial Neural Network; interconnected neuron দিয়ে pattern শেখে।
- **MLP:** Multi-Layer Perceptron; feed-forward neural network architecture।
- **Input layer:** Input feature গ্রহণ করে।
- **Dense layer:** প্রতিটি neuron আগের layer-এর output-এর সঙ্গে connected থাকে।
- **Neuron:** Network-এর basic processing unit।
- **ReLU:** Negative input-কে 0 করে এবং positive input অপরিবর্তিত রাখে; non-linearity যোগ করে।
- **Dropout(0.2):** Training-এর সময় randomly 20% neuron সাময়িকভাবে বাদ দেয়; overfitting কমাতে সাহায্য করে।
- **Overfitting:** Model training data খুব ভালো শেখে, কিন্তু নতুন data-তে ভালো perform করে না।
- **Adam:** Neural network-এর weights update করার optimizer।
- **MSE loss:** Prediction error-এর squared average কমানোর চেষ্টা করে।
- **MAE metric:** Training-এর সময় average absolute error দেখায়।
- **Epoch:** পুরো training dataset একবার model-এর মধ্য দিয়ে যাওয়া।
- **Batch size 64:** একবারে 64টি sample নিয়ে weight update করা।
- **Validation Split 0.1:** Training data-এর 10% validation-এর জন্য রাখা।
- **EarlyStopping:** Validation loss উন্নতি না করলে training বন্ধ করে।
- **patience=4:** টানা 4 epoch উন্নতি না হলে stop করার অনুমতি।
- **restore_best_weights=True:** সবচেয়ে ভালো validation performance-এর weights ফিরিয়ে আনে।
- `.flatten()` — prediction array-কে one-dimensional করে।

---

### 🔹 Cell 4 — LSTM Training

**⚙️ এই cell-এ কী হয়েছে?**
- **LSTM neural network** তৈরি করা হয়েছে।
- Input shape হিসেবে **24 time steps ও 14 features** দেওয়া হয়েছে।
- দুইটি LSTM layer ব্যবহার করা হয়েছে।
- Dropout দিয়ে overfitting কমানোর চেষ্টা করা হয়েছে।
- Dense layer দিয়ে final prediction তৈরি করা হয়েছে।
- Model train, predict, evaluate এবং save করা হয়েছে।

> 🗣️ **সহজভাবে:** LSTM-কে আগের ২৪ ঘণ্টার ধারাবাহিক data দেখিয়ে পরের ঘণ্টার electricity load predict করতে শেখানো হয়েছে।

**🔑 Important terms**
- **LSTM:** Long Short-Term Memory; এটি Recurrent Neural Network (RNN)-এর একটি type, যা sequence data-এর long-term pattern শেখার জন্য তৈরি।
- **RNN:** Sequential data নিয়ে কাজ করার neural network।
- **Time Series:** সময় অনুযায়ী সাজানো data; যেমন প্রতি ঘণ্টার electricity consumption।
- **LSTM(64):** Layer-এ 64টি LSTM unit।
- **return_sequences=True:** প্রতিটি time step-এর output পরের LSTM layer-এ পাঠায়।
- **return_sequences=False:** শুধু শেষ time step-এর output পাঠায়।
- **Dense(16, activation='relu'):** Final prediction-এর আগে 16টি neuron-এর dense layer।
- **Dense(1):** একটি numerical output, অর্থাৎ predicted load।
- **Input shape (24,14):** 24 ঘণ্টা × প্রতি ঘণ্টায় 14টি feature।

> 🆚 **ANN ও LSTM-এর পার্থক্য**<br>
> - **ANN** এখানে প্রতিটি **row-এর feature** দেখে prediction করে।
> - **LSTM** ধারাবাহিক **24-hour sequence** দেখে temporal pattern শেখে।

---

### 🔹 Cell 5 — Three Model Comparison ও Graph

**⚙️ এই cell-এ কী হয়েছে?**
- Random Forest, ANN ও LSTM-এর evaluation result DataFrame-এ রাখা হয়েছে।
- Result CSV হিসেবে save করা হয়েছে।
- MAE ও RMSE comparison bar chart তৈরি করা হয়েছে।
- প্রথম **100 test hour**-এর actual load ও তিনটি model-এর predicted load graph-এ দেখানো হয়েছে।
- Graph save করা হয়েছে।

> 🗣️ **সহজভাবে:** তিনটি model-এর prediction কতটা accurate তা table ও graph দিয়ে compare করা হয়েছে।

**🔑 Important terms**
- **Model Comparison:** একই evaluation metrics দিয়ে model-এর performance তুলনা।
- **Actual Load:** বাস্তবে মাপা electricity load।
- **Predicted Load:** Model-এর অনুমান করা electricity load।
- **Lower MAE/RMSE:** সাধারণত কম prediction error নির্দেশ করে।
- **Actual vs Predicted Plot:** দুইটি line কাছাকাছি থাকলে prediction visually ভালো মনে হয়।

> 🚨 **সতর্কতা:** এই cell-এ RF, ANN ও LSTM পুরো aligned test set-এ evaluate করা হয়েছে। পরের cell-এ ARIMA/SARIMA শুধু প্রথম 168 ঘণ্টায় evaluate করা হয়েছে। তাই পাঁচটি model-এর score তুলনার সময় **test period এক নয়**—এটি মাথায় রাখতে হবে।

---

### 🔹 Cell 6 — ARIMA ও SARIMA Training

**⚙️ এই cell-এ কী হয়েছে?**
- `statsmodels` install ও import করা হয়েছে।
- Training data-এর **শেষ 1440 ঘণ্টা** নেওয়া হয়েছে, অর্থাৎ 60 দিন।
- Test data-এর **প্রথম 168 ঘণ্টা** নেওয়া হয়েছে, অর্থাৎ 7 দিন।
- `ARIMA(2,1,2)` train করে 168-hour forecast করা হয়েছে।
- `SARIMA(1,1,1)(1,1,1,24)` train করে forecast করা হয়েছে।
- দুই model-এর MAE, RMSE ও R² calculate করে result list-এ যোগ করা হয়েছে।
- Updated five-model comparison CSV ও graph তৈরি করা হয়েছে।

> 🗣️ **সহজভাবে:** Random Forest, ANN ও LSTM-এর পাশাপাশি দুইটি statistical time-series model train করে মোট পাঁচটি model compare করা হয়েছে।

**🔑 Important terms**

**📉 ARIMA**
- Full form: **AutoRegressive Integrated Moving Average**।
- Time-series forecasting model।
- অতীতের value এবং past forecast error-এর pattern ব্যবহার করে future value predict করে।
- `order=(p,d,q)`:
  - `p=2`: AutoRegressive order।
  - `d=1`: Differencing একবার।
  - `q=2`: Moving Average order।

**🗓️ SARIMA**
- Full form: **Seasonal AutoRegressive Integrated Moving Average**।
- Seasonal pattern-সহ ARIMA।
- Daily বা weekly repeated pattern ধরতে পারে।
- `seasonal_order=(P,D,Q,s)`:
  - `P`: Seasonal AR order।
  - `D`: Seasonal differencing।
  - `Q`: Seasonal MA order।
  - `s=24`: 24-hour seasonal period।

> 🆚 **ARIMA vs SARIMA**<br>
> - **ARIMA** সাধারণ time-series pattern model করে।
> - **SARIMA** seasonal pattern-ও model করে।
> - এখানে **24-hour cycle** বিবেচনা করা হয়েছে।

> ❓ **কেন 1440 ও 168 নেওয়া হয়েছে?**<br>
> - 1440 hours = **60 days** training data।
> - 168 hours = **7 days** test data।
> - Statistical model দ্রুত train ও test করার জন্য ছোট window নেওয়া হয়েছে।

> 🚨 **গুরুত্বপূর্ণ evaluation note:** পাঁচটি model-এর comparison পুরোপুরি same test window-এ হয়নি। RF/ANN/LSTM-এর test window বড়, ARIMA/SARIMA-এর test window 168 hours। **Fair comparison-এর জন্য সব model-কে একই test period-এ evaluate করা উচিত।**

---

<a id="viva3"></a>

## 🎯 File 3 — Important Viva Topics (Sequence অনুযায়ী)

**❓ 1. Why do we use load forecasting?**<br>
✅ To estimate **future electricity demand** and support smart energy management.

**❓ 2. What is a target variable?**<br>
✅ The value that a machine learning model is **trained to predict**.

**❓ 3. What does `shift(-1)` do?**<br>
✅ It moves the **next row's value to the current row**, allowing us to create a next-hour prediction target.

**❓ 4. Why use chronological train-test split?**<br>
✅ Because time-series data must **preserve time order**. Past data is used for training and future data for testing.

**❓ 5. What is data leakage?**<br>
✅ It happens when information from **test or future data** improperly influences model training.

**❓ 6. Why use MinMaxScaler?**<br>
✅ It scales features to a common range, usually **0 to 1**.

**❓ 7. What is Lookback?**<br>
✅ The number of **previous time steps** used to predict a future value.

**❓ 8. What are MAE, RMSE and R²?**<br>
✅ MAE and RMSE measure prediction error; **lower is generally better**. R² measures how well the model explains target variation; **closer to 1 is generally better**.

**❓ 9. What is Random Forest?**<br>
✅ An **ensemble learning** method that combines multiple decision trees to make a prediction.

**❓ 10. What is ANN?**<br>
✅ Artificial Neural Network is a computing model inspired by **connected neurons** that learns patterns from data.

**❓ 11. What is an activation function?**<br>
✅ It adds **non-linearity** to a neural network. ReLU is one commonly used activation function.

**❓ 12. What is Dropout?**<br>
✅ A regularization technique that temporarily disables some neurons during training to **reduce overfitting**.

**❓ 13. What is EarlyStopping?**<br>
✅ A callback that **stops training** when validation performance stops improving.

**❓ 14. What is LSTM?**<br>
✅ Long Short-Term Memory is an **RNN architecture** designed to learn patterns from sequential data.

**❓ 15. Why use LSTM for electricity forecasting?**<br>
✅ Electricity consumption is **time-series data**, and LSTM can learn temporal patterns from previous hours.

**❓ 16. What is the difference between ANN and LSTM?**<br>
✅ ANN learns from **feature rows**, while LSTM is designed to learn from **sequential data**.

**❓ 17. What is ARIMA?**<br>
✅ AutoRegressive Integrated Moving Average is a **statistical time-series** forecasting model.

**❓ 18. What is SARIMA?**<br>
✅ Seasonal ARIMA extends ARIMA by considering **repeating seasonal patterns**.

**❓ 19. What does the 24 in SARIMA mean here?**<br>
✅ It represents a **24-hour seasonal period**.

**❓ 20. Why compare five models?**<br>
✅ To evaluate different **machine learning, deep learning and statistical** approaches and identify a suitable forecasting model.

---

<a id="file4"></a>

# 🧠 FILE 4 — Fuzzy Logic Expert System

## 📋 File Overview: এখানে কী করা হয়েছে?

এই ফাইলে **Fuzzy Logic** ব্যবহার করে smart decision-making system তৈরি করা হয়েছে।

**📥 System-এর input হলো:**
- ⚡ Predicted electricity load
- 🔋 Battery State of Charge (SoC)
- ☀️ Solar generation
- 💰 Electricity tariff

**📤 এগুলোর ভিত্তিতে system দুইটি output দেয়:**
- 🔋 Battery charge/discharge/idle decision
- 🔌 Appliance load shedding level

> ❓ **কেন করা হয়েছে?**<br>
> আগামী ঘণ্টার load বেশি হলে, battery-তে charge কম থাকলে, solar generation কেমন এবং electricity tariff কত—এসব বিবেচনা করে **smart energy management decision** নেওয়ার জন্য।

## 🔍 Cell-by-Cell Explanation

### 🔹 Cell 1 — Fuzzy Library Setup

**⚙️ এই cell-এ কী হয়েছে?**
- `scikit-fuzzy` install করা হয়েছে।
- Google Drive connect করা হয়েছে।
- NumPy, scikit-fuzzy এবং Matplotlib import করা হয়েছে।
- Project-এর plot folder নির্ধারণ করা হয়েছে।

> 🗣️ **সহজভাবে:** Fuzzy Logic system তৈরি ও graph দেখানোর জন্য প্রয়োজনীয় setup করা হয়েছে।

**🔑 Important terms**
- **scikit-fuzzy:** Python-এর fuzzy logic library।
- `skfuzzy.control`: Fuzzy input, output, rule ও control system তৈরি করতে ব্যবহৃত হয়।
- **NumPy:** Numerical calculation-এর library।

---

### 🔹 Cell 2 — Fuzzy Variables, Membership Functions ও Rules তৈরি

**⚙️ এই cell-এ কী হয়েছে?**
1. **চারটি input variable** তৈরি:
   - Predicted Load
   - Battery SoC
   - Solar Generation
   - Tariff Level
2. **দুইটি output variable** তৈরি:
   - Battery Action
   - Load Shedding
3. প্রতিটি variable-এর Low/Medium/High বা সংশ্লিষ্ট fuzzy category তৈরি।
4. **Triangular ও Trapezoidal** membership function নির্ধারণ।
5. মোট **10টি IF-THEN fuzzy rule** তৈরি।
6. সব rule একসঙ্গে `ControlSystem`-এ যুক্ত করা হয়েছে।

> 🗣️ **সহজভাবে:** System কী কী input পাবে, input-এর কোন অবস্থা Low/Medium/High হবে এবং কোন পরিস্থিতিতে কী decision নেবে—সেগুলো define করা হয়েছে।

**🔑 Important terms**

**🌫️ Fuzzy Logic**
- এমন logic যেখানে কোনো value একটি category-তে **পুরোপুরি বা আংশিকভাবে** belong করতে পারে।
- Membership degree সাধারণত **0 থেকে 1**-এর মধ্যে হয়।
- 0 মানে category-তে belong করে না; 1 মানে পুরোপুরি belong করে।

**📥 Antecedent**
- Fuzzy system-এর **input variable**।
- এখানে predicted load, battery SoC, solar generation ও tariff হলো Antecedent।

**📤 Consequent**
- Fuzzy system-এর **output variable**।
- এখানে battery action ও load shedding হলো Consequent।

**🌐 Universe**
- কোনো fuzzy variable-এর সম্ভাব্য numerical range।
- যেমন battery SoC-এর universe 0 থেকে 100।

**📐 Membership Function**
- কোনো input কতটা Low, Medium বা High—তা নির্ধারণ করে।

**🔺 `trimf()`**
- Triangular Membership Function তৈরি করে।

**⏢ `trapmf()`**
- Trapezoidal Membership Function তৈরি করে।

**🔋 SoC**
- State of Charge; battery-তে বর্তমানে কত শতাংশ charge আছে।

**💰 Tariff Level**
- `0` = Off-Peak, `1` = Normal, `2` = Peak।

**🔋 Battery Action**
- Negative value = **Discharge**।
- Zero-এর কাছাকাছি = **Idle**।
- Positive value = **Charge**।

**🔌 Load Shedding**
- প্রয়োজন অনুযায়ী কিছু appliance-এর electricity usage কমানো বা সাময়িকভাবে বন্ধ করার ব্যবস্থা।

**📜 Fuzzy IF-THEN Rule**
- নির্দিষ্ট condition সত্য হলে কী output হবে তা নির্ধারণ করে।
- `&` মানে **AND**।
- `|` মানে **OR**।

### 📜 ১০টি rule-এর সহজ সারাংশ

| # | Condition | ➡️ Decision |
|---|---|---|
| 1 | Peak + High Load + Battery ভালো | **Discharge, Moderate Shedding।** |
| 2 | Peak + High Load + Battery Critical | **Idle, Heavy Shedding।** |
| 3 | Solar High + Battery Full নয় | **Charge, No Shedding।** |
| 4 | Off-Peak + Battery Critical | **Charge, No Shedding।** |
| 5 | Load Low + Battery Full | **Idle, No Shedding।** |
| 6 | Load Medium + Peak + Battery Full | **Discharge, No Shedding।** |
| 7 | High Load + Normal Tariff + No Solar + Moderate Battery | **Discharge, Moderate Shedding।** |
| 8 | Low/Medium Load + Normal/Off-Peak | **Idle, No Shedding।** |
| 9 | High Load + High Solar | **Charge, No Shedding।** |
| 10 | High Load + Critical Battery + No Solar | **Idle, Heavy Shedding।** |

> ⚠️ **মনে রাখবে:** Fuzzy rule **একাধিক একই সময়ে activate** হতে পারে। Fuzzy system সেগুলো combine করে final output তৈরি করে।

---

### 🔹 Cell 3 — Membership Function Graph

**⚙️ এই cell-এ কী হয়েছে?**
- **2×2 layout**-এ চারটি graph তৈরি করা হয়েছে।
- Predicted Load-এর membership functions plot করা হয়েছে।
- Battery SoC-এর membership functions plot করা হয়েছে।
- Solar Generation-এর membership functions plot করা হয়েছে।
- Load Shedding-এর membership functions plot করা হয়েছে।
- Graph PNG হিসেবে save করা হয়েছে।

> 🗣️ **সহজভাবে:** Low, Medium, High ইত্যাদি category-এর curve কেমন, তা graph দিয়ে দেখানো হয়েছে।

**🔑 Important terms**
- **Visualization:** Data বা function graph দিয়ে দেখানো।
- `var.universe` — X-axis-এর possible input values।
- `term.mf` — membership degree values।
- `legend()` — কোন line কোন category তা দেখায়।

---

### 🔹 Cell 4 — Fuzzy Simulation ও Four Scenario Testing

**⚙️ এই cell-এ কী হয়েছে?**
1. `run_fuzzy_expert()` function তৈরি করা হয়েছে।
2. Function-এ load, battery, solar ও tariff input নেওয়া হয়েছে।
3. `ControlSystemSimulation` তৈরি করা হয়েছে।
4. `np.clip()` দিয়ে input নির্দিষ্ট range-এ রাখা হয়েছে।
5. `sim.compute()` দিয়ে fuzzy rules execute করা হয়েছে।
6. Battery score থেকে **Charge/Discharge/Idle** decision তৈরি করা হয়েছে।
7. Shedding score থেকে **Heavy/Moderate/Normal** decision তৈরি করা হয়েছে।
8. Decision-এর কারণ বোঝাতে explanation তৈরি করা হয়েছে।
9. চারটি real-life scenario দিয়ে system test করা হয়েছে।

> 🗣️ **সহজভাবে:** আগের cell-এ তৈরি করা rules এবার বাস্তবে input দিয়ে চালানো হয়েছে এবং system কী decision দেয় তা পরীক্ষা করা হয়েছে।

**🔑 Important terms**
- **ControlSystemSimulation:** তৈরি করা fuzzy control system চালানোর simulation object।
- **sim.input:** Simulation-এ input value দেওয়া।
- **sim.compute():** Fuzzy rules evaluate করে final output calculate করা।
- **sim.output:** Calculated output পাওয়া।
- **np.clip():** কোনো value-কে নির্দিষ্ট minimum ও maximum range-এর মধ্যে রাখা।
- **try-except:** Error হলে alternative/fallback action চালানো।
- **Fallback:** মূল calculation কাজ না করলে ব্যবহৃত backup decision।
- **round(value, 2):** Decimal-এর পর দুই ঘর রাখা।
- **return:** Function থেকে result ফেরত দেওয়া।
- **Scenario Testing:** বিভিন্ন সম্ভাব্য situation দিয়ে system পরীক্ষা করা।

### 🔋 Battery decision threshold

| Score | Decision |
|---|---|
| `> 20` | 🟢 **Charge Battery।** |
| `< -20` | 🔴 **Discharge Battery।** |
| অন্যথায় | ⚪ **Idle।** |

### 🔌 Load shedding threshold

| Score | Decision |
|---|---|
| `>= 60` | 🔴 **Heavy Shedding।** |
| `>= 30` | 🟡 **Moderate Shedding।** |
| অন্যথায় | 🟢 **Normal Operation।** |

### 🧪 চারটি scenario

1. 🌆 Peak Evening + High Load + Good Battery।
2. 🪫 Peak Evening + High Load + Critical Battery।
3. ☀️ Sunny Noon + Low Load + Low Battery।
4. 🌙 Midnight Off-Peak + Critical Battery।

> 💬 **Explanation system:** System শুধু decision দেয় না, বরং Peak tariff, High load, Strong solar বা Critical battery-এর মতো **কারণও text হিসেবে দেখায়।**

> 🚨 **Important technical note:** এই code decision **calculate ও print** করে। এটি নিজে বাস্তব battery বা appliance switch operate করে না; hardware control-এর জন্য আলাদা integration দরকার।

---

<a id="viva4"></a>

## 🎯 File 4 — Important Viva Topics (Sequence অনুযায়ী)

**❓ 1. What is Fuzzy Logic?**<br>
✅ Fuzzy Logic handles uncertain conditions by using **degrees of membership between 0 and 1**.

**❓ 2. Why use Fuzzy Logic in EcoGrid?**<br>
✅ To make smart **battery and appliance management** decisions using load, battery charge, solar generation and tariff.

**❓ 3. What is Antecedent?**<br>
✅ Antecedent represents the **input variables** of a fuzzy system.

**❓ 4. What is Consequent?**<br>
✅ Consequent represents the **output variables** of a fuzzy system.

**❓ 5. What is a Membership Function?**<br>
✅ It determines **how much a value belongs** to a fuzzy category.

**❓ 6. What is the difference between trimf and trapmf?**<br>
✅ `trimf` creates a **triangular** membership function; `trapmf` creates a **trapezoidal** membership function.

**❓ 7. What is SoC?**<br>
✅ **State of Charge**; it indicates the remaining battery charge as a percentage.

**❓ 8. What is a fuzzy rule?**<br>
✅ An **IF-THEN** condition that defines the system's response to input conditions.

**❓ 9. What does AND mean in fuzzy rules?**<br>
✅ **All** connected conditions must contribute to the rule.

**❓ 10. What does OR mean in fuzzy rules?**<br>
✅ **Any** of the connected conditions can contribute to the rule.

**❓ 11. What is Defuzzification?**<br>
✅ It converts the fuzzy output into a **crisp numerical value**. In this project, the simulation produces numerical output scores that are then interpreted as actions.

**❓ 12. What is Load Shedding?**<br>
✅ **Reducing or temporarily disconnecting** selected electrical loads to manage demand.

**❓ 13. Why use scenario testing?**<br>
✅ To check how the expert system responds under **different practical conditions**.

**❓ 14. What does `sim.compute()` do?**<br>
✅ It **evaluates the fuzzy rules** and calculates the system outputs.

---

<a id="revision"></a>

# 🚀 Final Quick Revision — পুরো Project একসঙ্গে

| File | Main Technique | Main Output |
|---|---|---|
| 🧹 **1. Data Preparation** | Cleaning, Resampling, Feature Engineering | Clean hourly dataset |
| 🧩 **2. Clustering** | StandardScaler, K-Means, PCA | Four usage categories |
| 📈 **3. Forecasting** | Random Forest, ANN, LSTM, ARIMA, SARIMA | Next-hour load prediction and model comparison |
| 🧠 **4. Fuzzy System** | Membership Functions, IF-THEN Rules | Battery and load-shedding decisions |

## 🎤 Project নিয়ে Sir প্রশ্ন করলে যেভাবে explain করবে

**❓ Q: Explain your EcoGrid project briefly.**

> EcoGrid is a **smart electricity management project**. First, we collected and processed electricity consumption data and converted it into hourly data. Then, we used **K-Means clustering** to identify different electricity usage patterns. After that, we trained **five forecasting models** to predict the next hour's electricity load. Finally, we developed a **Fuzzy Logic Expert System** that uses predicted load, battery charge, solar generation and electricity tariff to suggest battery actions and appliance load management.

## ⭐ সবচেয়ে জরুরি ১৫টি Topic — আগে এগুলো পড়বে

1. **Data Preprocessing**
2. **Missing Value ও Interpolation**
3. **Resampling**
4. **Feature Engineering**
5. **Lag Feature ও Rolling Mean**
6. **StandardScaler**
7. **K-Means Clustering**
8. **Inertia ও Elbow Method**
9. **Silhouette Score**
10. **PCA**
11. **Train-Test Split ও Data Leakage**
12. **MAE, RMSE ও R²**
13. **Random Forest, ANN ও LSTM**
14. **ARIMA ও SARIMA**
15. **Fuzzy Logic, Membership Function ও IF-THEN Rules**

## ⏰ ১ ঘণ্টায় একটি File Revision করার নিয়ম

| সময় | কী করবে |
|---|---|
| ⏱️ **৫ মিনিট** | File Overview ও পুরো flow পড়বে |
| ⏱️ **১৫ মিনিট** | Cell-by-cell কাজ বুঝবে |
| ⏱️ **২০ মিনিট** | Important topics ও definitions পড়বে |
| ⏱️ **১০ মিনিট** | Input → Process → Output নিজে বলবে |
| ⏱️ **১০ মিনিট** | Viva questions না দেখে উত্তর দেওয়ার চেষ্টা করবে |

---

> 🌟 **শেষ পরামর্শ:** Code-এর প্রতিটি parameter মুখস্থ করার চেয়ে প্রতিটি cell-এর **purpose, input, process, output এবং reason** বোঝা বেশি জরুরি। কোনো topic-এর উত্তর দিতে না পারলে শুধু সেই topic-টি আবার পড়বে—পুরো file নতুন করে শুরু করবে না।