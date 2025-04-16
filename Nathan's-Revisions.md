Below is an organized markdown version of the refined project idea:

---

# Week-Long Delivery Scheduling Optimization

## Overview
This project focuses on optimizing a week's worth of deliveries for a vendor by considering multiple data points. The goal is to leverage machine learning (using Microsoft’s ML libraries) rather than generative AI to build an efficient scheduling engine for deliveries.

## Problem Statement
Design a system to schedule deliveries by taking into account:
- Driver schedules, certifications, and abilities (truck vs car)
- Vehicle availability (trucks, cars)
- Order delivery deadlines
- Patient availability (morning, evening) and addresses
- Product information including historical setup times and certification requirements

## Approach and Key Considerations
- **Machine Learning Implementation:**  
  Use Microsoft’s machine learning libraries to analyze data and optimize scheduling.  
- **Mapping via Geocoordinates:**  
  For the MVP, perform calculations with geocoordinates to determine clusters of nearby delivery addresses instead of integrating a full-fledged mapping service like Google Maps.
- **Data-Driven Demo:**  
  The demo can highlight additional data points that could be integrated in a more advanced version.

## Data Requirements
Each dataset will be provided in a separate JSON file.

### 1. Product Information
- **Total Products:** 10  
- **Attributes for Each Product:**
  - **Product ID:** Combined name and ID (e.g., "CPAP_X500")
  - **Required Vehicle Type:** Truck or Car
  - **Required Certification:** Options such as Respiratory, Basic, Complex, Mobility, and Hospital Beds

### 2. Setup Time Data
- **For Each Product:**  
  Generate 30 historical individual setup times (in minutes)

### 3. Orders
- **Total Order Records:** 50  
- **Attributes for Each Order:**
  - **Order ID**
  - **Patient Name**
  - **Address:** Should be real addresses
  - **Geocoordinates:** Latitude and longitude for each address
  - **Patient’s Preferred Time Window:** Morning or Evening
  - **Product IDs:** One or more products included in the order
  - **Delivery Deadline Date**

### 4. Driver Information
- **Total Driver Profiles:** 3  
- **Attributes for Each Driver:**
  - **Name**
  - **Certifications:** A list comprising combinations of certifications (Respiratory, Basic, Complex, Mobility, Hospital Beds)
    - **Suggested Profiles:**
      - Driver 1: Respiratory and Basic
      - Driver 2: Mobility, Hospital Beds, and Basic
      - Driver 3: All available certifications
  - **Weekly Schedule:** Indication of available/unavailable days and half-day slots
  - **Vehicle Eligibility:** Which vehicle types the driver can operate (truck and/or car)

### 5. Vehicle Information
- **Total Vehicles:** 3  
- **Attributes for Each Vehicle:**
  - **Vehicle ID**
  - **Type:** Truck or Car

### 6. Office Information
- **Attributes:**
  - **Office Address**
  - **Office Geocoordinates:** This location will serve as the starting/ending point for all delivery routes

## Next Steps
- **Data Simulation:**  
  @Uladzislau Kisialiou is encouraged to start working on creating simulated JSON data files for each of the above categories.
- **Team Discussion:**  
  A meeting in the AM will be held to review this refined approach and align further on the data requirements and implementation strategy.

---

This markdown structure outlines the refined problem, the approach to solving it, and the specific data points needed for development and demonstration.