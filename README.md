# 🎧 Spotify Music Mood & Insights Analyzer

An end-to-end data analytics and visualization project that processes and analyzes a dataset of **114,000+ tracks**. This project reverse-engineers a custom **"Mood Index"** using advanced data manipulation techniques in **Pandas** and **NumPy**, finalized with rich data visualizations via **Matplotlib** and **Seaborn**.

## 🛠️ Tech Stack & Libraries
* **Python** (Core language)
* **Pandas** (Data cleaning, grouping, and aggregation)
* **NumPy** (Vectorized calculations and multi-condition mapping)
* **Matplotlib & Seaborn** (Advanced data visualization)
* **Jupyter Notebook** (Interactive development environment)

## 🚀 Key Features & Technical Highlights

* **Data Preprocessing & Cleaning:** Handled missing values and eliminated over **24,000 duplicate tracks** using Pandas `drop_duplicates()` to ensure absolute statistical integrity.
* **Vectorized Feature Engineering:** Normalized raw track `tempo` (BPM) values using **Min-Max Scaling** and engineered a custom mathematical model to calculate a precise index:
  
  $$Mood\ Index = (Energy \times 0.4) + (Valence \times 0.4) + (Normalized\ Tempo \times 0.2)$$

* **High-Performance Categorization:** Implemented NumPy's `np.select()` for ultra-fast conditional mapping ($89k+$ rows processed in $<0.1$ seconds) to group tracks into *Energetic/Mutlu*, *Chill/Odaklanma*, and *Melankolik/Duygusal*.
* **Data-Driven Insights:** Leveraged Pandas `groupby` and `value_counts` to extract cultural and genre-specific music insights (e.g., extracting the highest energy artists and classifying genre extremes like *sleep* vs. *party*).

## 📊 Visualizations
The project includes automated plotting features that generate:
1. A **Pie Chart** showing the overall distribution of musical moods across the dataset.
2. A **Bar Plot** highlighting the statistical extremes of the most energetic and melancholic genres.