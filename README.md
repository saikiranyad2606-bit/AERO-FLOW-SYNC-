# ✈️ AeroFlow Sync — Arrival Manager (AMAN) Simulation System

AeroFlow Sync is an aviation automation project that simulates a **slot-based Arrival Manager (AMAN)** used in modern Air Traffic Flow Management (ATFM). The system analyzes inbound aircraft traffic and optimizes landing sequences at a busy airport by balancing runway capacity, aircraft separation rules, and operational constraints.

The project demonstrates how automated flow-management systems help reduce congestion, improve runway utilization, and minimize unnecessary airborne holding.

---

# Project Overview

Airports often face arrival congestion when multiple aircraft approach within short time intervals. When demand exceeds runway capacity, delays and holding patterns increase, leading to higher fuel consumption and operational inefficiencies.

AeroFlow Sync models how an **Arrival Manager system** organizes inbound aircraft traffic by:

* Monitoring arrival demand
* Evaluating runway capacity
* Sequencing aircraft using wake turbulence separation
* Assigning optimized landing slots
* Applying speed control or holding strategies when needed

The system also tracks operational metrics such as congestion levels, delay impact, and estimated fuel burn.

---

# Key Features

* Slot-based aircraft arrival sequencing
* Wake turbulence separation logic
* Automatic prioritization of emergency flights
* Speed control to absorb minor delays
* Holding pattern assignment for large delays
* Fuel burn estimation based on aircraft weight class
* Congestion detection and traffic pressure forecasting
* Real-time ATC-style monitoring via Telegram
* Operational analytics logging in Google Sheets

---

# Technologies Used

* **n8n** – Workflow automation and scheduling engine
* **JavaScript** – Core AMAN sequencing logic
* **Telegram Bot API** – Real-time monitoring interface
* **Google Sheets API** – Data logging and analytics

---

# System Workflow

1. Flight arrival data enters the automation workflow.
2. The system calculates current runway demand and capacity.
3. Aircraft are sequenced according to wake turbulence separation rules.
4. Landing slots are assigned based on arrival priority and ETA.
5. Speed control is applied for small delays.
6. Holding patterns are assigned when capacity limits are exceeded.
7. Operational metrics and flight data are logged for analytics.

---

# Example Operational Metrics

The system generates analytics such as:

* Total inbound aircraft
* Runway utilization
* Aircraft in holding
* Delay minutes
* Estimated fuel burn impact
* Congestion level indicators

---

# Project Purpose

AeroFlow Sync was developed to explore how **automation and aviation analytics** can improve airport arrival operations. It demonstrates concepts similar to real-world **Arrival Manager (AMAN)** systems used by air navigation service providers and airline operations centers.

---

# Future Improvements

* Integration with **live ADS-B flight data**
* Machine learning models for **arrival time prediction**
* Advanced runway scheduling algorithms
* Visualization dashboard for traffic analytics
* Multi-airport flow coordination

---

# Author

Developed as part of research and experimentation in **AI-driven aviation operations, automation, and air traffic flow management systems**.
