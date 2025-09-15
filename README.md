# 🚖 Urban Mobility Patterns: Unsupervised Learning Insights from Taxi Data  

[📽️ Demo Video](https://github.com/Shirazzzzz/Unsupervised-Taxi-ML-for-Turbo-Pickup/assets/97777320/30bc2bef-9a42-4c40-a997-6268057fd403)  

This project explores **urban mobility patterns** using taxi data and unsupervised learning.  
The goal is to improve **pickup efficiency** for both small operators and large companies like Uber by clustering pickup locations intelligently.  

---

## 🔹 Clustering the City  
The entire geography of **New York City** is divided into **8 broad clusters** using **k-means**.  

Different algorithms produce different types of clusters—our choice depends on the business goal.  

<p align="center">
  <img width="194" alt="kmeans_vs_density" src="https://github.com/user-attachments/assets/6ae1862f-6a06-4c78-9ced-1059e7f1a277">
</p>  

For example, **k-means vs density-based**:  
- K-means gives broad, balanced clusters (ideal for resource allocation).  
- Density-based methods capture irregular shapes but may not suit our use case.  

---

## 🔹 Choosing the Optimal K  
Elbow and Silhouette methods suggested **k=2**.  

<img width="281" alt="elbow_plot" src="https://github.com/user-attachments/assets/706fc81c-f098-4edf-beb1-793dc6e967f1"> 
<img width="295" alt="silhouette_score" src="https://github.com/user-attachments/assets/23a88dfd-e433-45bf-96e7-8469ac0c13b2">  

But “2 clusters” is not practical (like splitting all cabs into North vs South).  
👉 We chose **k=8**, a balance between optimality and practicality.  

---

## 🔹 Refining Clusters with HDBSCAN  
Once broad clusters are formed, we drill down using **HDBSCAN**.  

<img width="282" alt="hdbscan_example1" src="https://github.com/user-attachments/assets/46e8e79f-4e56-4188-9fb8-d3060e39c454">  
<img width="281" alt="hdbscan_example2" src="https://github.com/user-attachments/assets/d53e8b3e-b273-4986-ad31-21c94a6da5d3">  

Why HDBSCAN?  
- It’s hierarchical and uses **Minimum Spanning Trees (MSTs)**.  
- More robust for irregular, real-world patterns.  

<img width="413" alt="mst_in_hdbscan" src="https://github.com/user-attachments/assets/b7b80ee4-fd16-48c8-8fef-ca7ea5ba94a6">  

---

## 🔹 Fine-Tuning for Business Needs  

### 1. Efficient Parameter Search  
- Tuning `min_samples` & `min_size` was expensive (~30 mins/run).  
- Solution: **Binary Search** within identified ranges → Faster, log(R) attempts.  

### 2. Small vs Big Businesses  
- **Small fleet (~30 cabs):** Generalized clusters → only 2 key pickup zones.  
- **Large fleet (~40k cabs):** Can sustain 25+ detailed clusters.  

<img width="235" alt="big_business_plot" src="https://github.com/user-attachments/assets/8ab17179-b036-4880-90ed-09ca6ed5fd82">  
<img width="181" alt="small_business_plot" src="https://github.com/user-attachments/assets/34c6c113-a5b6-4eec-9ec5-ec739d365a50">  

✅ Achieved **average cluster score = 1 (perfect)** for both scenarios.  

---

## 🔹 Additional Data Insights  

### 📊 Ride Pattern Analysis (Lat/Lon Dataset)  
- Clear weekday vs weekend contrast → 7 AM office commute & 5 PM return peak.  
- “9-to-5” professionals dominate weekday demand.  

<img width="300" alt="weekday_weekend_pattern" src="https://github.com/Shirazzzzz/Unsupervised-Taxi-ML-for-Turbo-Pickup/assets/97777320/144ecd3f-15ae-4407-99f6-86b25a3128be">  

---

### 📊 Dispatch Dataset Analysis  
- **Base B02764**: Largest variation → major hub / high demand.  
- Smaller bases: More consistent, localized activity.  

<img width="400" alt="dispatch_variation" src="https://github.com/Shirazzzzz/Unsupervised-Taxi-ML-for-Turbo-Pickup/assets/97777320/ad0af2f0-2ec8-4a31-89cf-94017476d8e7">  

---

## 🔹 Deliverables  
- Hourly & Weekly dynamic plots (small vs big businesses).  
- Interactive visualizations (Folium, Matplotlib, Seaborn).  
- Logged outputs for better interpretability.  

---

✨ **In short:**  
This project combines **k-means for macro-zones** + **HDBSCAN for fine-tuned micro-clusters**, tailored for both **startups with small fleets** and **giants like Uber**.  
