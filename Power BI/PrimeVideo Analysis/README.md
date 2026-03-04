# Prime Video Analytics Dashboard

This repository contains a detailed Power BI dashboard analyzing Amazon Prime Video’s global content library. It explores title distribution, genres, ratings, directors, country trends, and release-year patterns through rich visualizations and KPIs.

![Dashboard Preview](PrimeVideo.png)

---

## 📊 Dashboard Highlights

### **1. Key Metrics**
- **Total Titles:** 9,655  
- **Total Ratings:** 25  
- **Total Directors:** 5,771  
- **Total Genres:** 519  
- **Dataset Range:** 1920–2021  

These KPIs provide a quick overview of dataset size and variety.

---

## 🎞️ Visual Components

### **✔ Shows and Ratings**
A bar chart showing distribution of titles by rating categories (G, PG, PG-13, R, TV-14, etc.). Helps understand audience segmentation.

### **✔ Genres and Shows**
Top genres such as Drama, Comedy, Documentary, Action, Kids, and Suspense. Identifies the most content-rich categories.

### **✔ Movies vs TV Shows**
A donut chart breaking down the dataset into:
- **Movies (~81%)**
- **TV Shows (~19%)**

### **✔ Country-based Distribution**
A world choropleth map visualizing the number of titles produced by each country.

### **✔ Release Year Trends**
A line chart showing how content production evolved over time for both Movies and TV Shows. Noticeable growth after 2010.

---

## 🛠️ Tools & Technologies Used

- **Power BI:** Main dashboard creation and data modeling  
- **DAX:** For creating custom measures and calculated columns  
- **Power Query:** Data cleaning, transformations, and schema alignment  
- **Excel/CSV:** Dataset handling and preprocessing  
- **Map Visuals:** For geographical analysis  
- **Custom KPIs & Cards:** Displaying aggregated insights  

---

## 📁 Repository Structure

```
|-- README.md
|-- data/
|   |-- prime_video_titles.csv
|-- PrimeVideo.png
|-- PrimeVideoDashboard.pbix
```

---

## 🚀 How to Use This Project

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/PrimeVideoDashboard.git
   ```
2. Open the `.pbix` file in **Power BI Desktop**.
3. Refresh the dataset if needed.
4. Modify or extend visualizations as desired.

---

## 📌 Insights Summary

- Prime Video hosts a **massive global catalog** dominated by Movies.
- **Drama and Comedy** are the platform’s most prevalent genres.
- Content production surged after **2010**, reflecting the streaming boom.
- Strong global distribution with productions spanning **100+ countries**.
- Rating categories suggest a mixed audience, with significant adult-focused content.

---

## 📜 License
This project is open-source under the MIT License.

---

## ✨ Author
**Manish Yerram**  
Graduate Research Assistant, Georgia State University  
LinkedIn: https://www.linkedin.com/in/manish-yerram-0b0087115/

