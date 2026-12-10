# 🍲 FoodBite — Live Bridge
**Zero Food Waste. Zero Hunger.**

FoodBite is a real-time restaurant-to-NGO food redistribution web platform that bridges the gap between surplus restaurant meals and verified relief organizations within minutes[cite: 1]. Built to prevent daily food wastage at restaurants, bakeries, and events while ensuring safe, hygienic, and rapid distribution to shelters and families in need[cite: 1, 2].

🌐 **Live Demo:** [foodbite-ochre.vercel.app](https://foodbite-ochre.vercel.app/)[cite: 3]

---

## ✨ Key Features

* **Dual-Portal Experience:** Seamless switching between **Restaurant & Public View** and the **NGO Portal**[cite: 1, 3].
* **Live Rescue Pipeline & Telemetry:** Real-time tracking of total meals rescued, active batches ready for pickup, verified partner NGOs, and $\text{CO}_2$ emissions prevented[cite: 1].
* **Real-Time Surplus Food Feed:** Filterable marketplace (`All Batches`, `Available`, `Claimed by NGO`, `Distributed`) with search by food item, restaurant, or city, and category filters[cite: 3].
* **Instant Batch Posting & Hygiene Pledge:** Restaurants can log leftover batches with serving counts, safe pickup windows, location details, and a mandatory Food Safety & Hygiene Pledge[cite: 7].
* **Verified NGO & Shelter Network:** Directory of audited relief partners (including Saylani Welfare, Edhi Foundation, Akhuwat, Alkhidmat, and Robin Hood Army) displaying coverage areas, daily meal capacities, helplines, and active pickups[cite: 2, 4].
* **Social & Environmental Impact Analytics:** Interactive weekly meals rescued trend chart, surplus category breakdown (`Cooked Meals`, `Bakery & Desserts`, `Raw Produce`), and a Community Impact Champions leaderboard[cite: 5, 6].

---

## 📸 Platform Preview

### 1. Hero & Live Network Telemetry
![FoodBite Hero](daud%20project/screenshots/1.jpg)

### 2. Three-Stage Redistribution Architecture
![How FoodBite Works](daud%20project/screenshots/2.png)

### 3. Live Surplus Food Marketplace
![Live Food Feed](daud%20project/screenshots/3.jpg)

### 4. Verified NGO & Shelter Network
![Partner NGOs](daud%20project/screenshots/4.png)

### 5. Social & Environmental Impact Dashboard
![Impact Analytics](daud%20project/screenshots/5.png)

### 6. Community Impact Champions
![Community Champions](daud%20project/screenshots/6.png)

### 7. Restaurant Donation Portal (Post Surplus Batch)
![Donate Food Modal](daud%20project/screenshots/7.jpg)

---

## 🔄 How It Works

1. **Restaurant Lists Surplus:** At closing time or post-event, restaurant managers log leftover fresh meals, serving quantities, hygiene verification, and a safe pickup window in under 30 seconds[cite: 2].
2. **NGOs Claim in Real Time:** Verified NGOs view live batches on the feed, claim available food (with duplicate-claim prevention), and dispatch a volunteer rider[cite: 2].
3. **Safe Pickup & Distribution:** Food is collected before expiry and distributed to slums, shelters, and daily-wage laborers, automatically updating platform impact metrics[cite: 2].

---

## 🛠️ Tech Stack

* **Frontend:** HTML5, CSS3, JavaScript (Single-Page Architecture)
* **Data Visualization:** Responsive Bar & Donut Charts for live sustainability telemetry[cite: 5]
* **State Persistence:** Local client-side state management for live demo persistence[cite: 1]
* **Deployment:** Vercel[cite: 3]

---

## 🚀 Getting Started Locally

```bash
# Clone the repository
git clone [https://github.com/sherazi924/FoodBite.git](https://github.com/sherazi924/FoodBite.git)

# Navigate to the project folder
cd "FoodBite/daud project"

# Open index.html in your browser (or use VS Code Live Server)
