# 🎧 Spotify Streaming Performance — Power BI Dashboard

## 📌 Project Overview

This project explores **Spotify streaming performance** using Microsoft Power BI. The objective was to analyse streaming patterns across genres, artists, artist types, and different forms of artist participation.

The dashboard was developed as an exploratory data visualisation project to strengthen my ability to transform raw data into meaningful visual insights and communicate findings through an interactive BI dashboard.

The analysis focuses on questions such as:

- Which genres generate the most streams?
- Does the number of entries within a genre correspond to its total streaming volume?
- How do Solo, Lead, Collaborative and Feature streams contribute to overall streaming performance?
- Which artists have the highest total streaming volumes?
- How does streaming performance differ between Solo artists and Groups?
- Which genres and artists demonstrate stronger collaborative or featured streaming activity?

---

## 🛠️ Tools & Technologies

| Tool                   | Purpose                                      |
| ---------------------- | -------------------------------------------- |
| **Microsoft Excel**    | Data preparation and cleaning                |
| **Microsoft Power BI** | Data visualisation and dashboard development |
| **Power Query**        | Data transformation and preparation          |

---

## 📊 Dataset

The project uses a Spotify Streaming Performance dataset containing 500 entries across multiple genres and artists.

The dataset includes information relating to:
- Artist Name
- Artist Type
- Sex
- Primary Genre
- Country of Origin
- Year of Debut
- Total Streams
- Solo Streams
- Lead Streams
- Feature Streams
- Collaborative Streams
- Percentage-based streaming metrics

> **Note:** The analysis reflects the contents of the provided dataset and should not be interpreted as a representation of Spotify's entire catalogue or the global music industry.

---

## 🧹 Data Preparation

The original dataset was provided as a CSV file and was initially imported into Microsoft Excel for preparation.

During the preparation process, particular attention was given to ensuring that numerical fields were correctly interpreted as numerical data rather than text.

For example, the **Total Streams** field initially required conversion from text to a numerical format so that it could be correctly aggregated within Power BI.

The prepared dataset was subsequently imported into Power BI for further analysis and visualisation.

---

## 📈 Dashboard

The Power BI dashboard explores streaming performance from several perspectives.

### 1. Overall Streaming Performance

The dashboard compares total streaming volume across genres and examines the number of entries represented by each genre.

Hip-Hop records the highest total streams of about  **2.13 trillion streams**, followed by Pop at around **2.00 trillion**. Hip-Hop also has the highest number of entries, with 115, followed by Pop with 102.

### 2. Streaming Type by Genre

Streaming performance is examined according to:

* Solo Streams
* Lead Streams
* Collaborative Streams
* Feature Streams

This allows the analysis to explore how different forms of artist participation contribute to streaming performance across genres.

### 3. Artist-Level Performance

The dashboard also examines individual artists and their total streaming performance, including the proportion of streams attributed to Solo, Collaborative and Featured activity.

Examples of high-streaming artists identified during the analysis include **Drake, Taylor Swift and Bad Bunny**.

### 4. Solo Artists vs Groups

The dashboard compares total streaming performance between Solo artists and Groups.

Within this dataset, Solo artists account for substantially more total streaming volume than Groups, with approximately **6.7 trillion streams compared with 1.7 trillion**.

---

## 🔎 Key Insights

📄 **For a more detailed breakdown of the findings, see [`Insights.md`](Insights.md).**

---

## 💡 Key Learning Outcomes

This project helped me strengthen my practical understanding of **Power BI and data visualisation**, particularly:

- Importing and preparing datasets for Power BI
- Identifying and resolving data-type issues
- Using Power Query for data transformation
- Selecting appropriate visualisations for different analytical questions
- Conditional Formating
- Comparing measures across different segments
- Identifying patterns, relationships and outliers
- Translating visual observations into written analytical insights
- Designing a dashboard around a series of analytical questions rather than individual charts

---

## 🚀 Future Improvements

Potential improvements for a future version of this project include:

* Creating a dedicated **Top 10 Artists** analysis
* Creating a **Top 10 Songs/Albums** analysis
* Investigating average streams per entry by genre.
* Improving dashboard layout and visual hierarchy
* Adding DAX measures
* Developing a more polished executive-style dashboard

---

## 🎯 Project Objective

This project was created as part of my ongoing development in **Data Analytics and Business Intelligence**. However, focusing on **raw data → analysis → visualisation → insight** instead of just producing charts.

---

## 👤 Author

**Thando `Given` Guambe**
