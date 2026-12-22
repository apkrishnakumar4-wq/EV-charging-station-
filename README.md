# EV-charging-station-
EV charging station Cluster 

Introduction:

EV Charging Station Clustering is a project that focuses on analyzing electric vehicle charging station data. It helps to understand the distribution, availability, and charging capacity of different stations. By analyzing important details such as location, charging power, and station usage, the project groups similar charging stations based on their characteristics. This helps in understanding charging station patterns and supports better planning and management of EV charging infrastructure.

Overall Objective:

The main objective of this project is to analyze and group EV charging stations based on their similarities, such as location, charging capacity, and usage. It aims to identify patterns in charging station data and support efficient planning, management, and utilization of EV charging facilities.
project kaggle link : https://www.kaggle.com/code/apkrishnakumar/ev-charging-station
  # import libraries 
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import os

sns.set_style("whitegrid")
print("Libraries Imported Successfully")


# Create EV Charging Dataset

print("Dataset Shape:", df.shape)

print("\nDataset Information:")
df.info()

print("\nStatistical Analysis:")
print(df.describe())

# Dataset Information
 
df = df.drop_duplicates()

df = df.dropna()

print("Cleaned Dataset:")
print(df)


#  Data Cleaning

plt.figure(figsize=(10,5))

sns.barplot(data=df, x='Station', y='Power_kW')

plt.title("EV Charging Station Power Analysis")
plt.xlabel("Charging Station")
plt.ylabel("Power (kW)")

plt.show()

# Charging Power Analysis

plt.figure(figsize=(10,5))

plt.plot(df['Station'], df['Energy_kWh'],
         marker='o', linewidth=2)

plt.title("Electricity Consumption Analysis")
plt.xlabel("Charging Station")
plt.ylabel("Energy Consumption (kWh)")

plt.show()

# Electricity Consumption Analysis
 plt.figure(figsize=(8,5))

plt.pie(
    df['Cost'],
    labels=df['Station'],
    autopct='%1.1f%%',
    startangle=90
)

plt.title("EV Charging Cost Distribution")

plt.show()

# Charging Cost Analysis

plt.figure(figsize=(10,5))

sns.barplot(
    data=df,
    x='Station',
    y='Charging_Time'
)

plt.title("Charging Duration Analysis")
plt.xlabel("Charging Station")
plt.ylabel("Charging Time (Minutes)")

plt.show()


# Charging Duration Analysis

plt.figure(figsize=(10,5))

sns.barplot(
    data=df,
    x='Station',
    y='Charging_Time'
)

plt.title("Charging Duration Analysis")
plt.xlabel("Charging Station")
plt.ylabel("Charging Time (Minutes)")

plt.show()


# Power vs Energy Analysis

plt.figure(figsize=(8,5))

sns.scatterplot(
    data=df,
    x='Power_kW',
    y='Energy_kWh',
    hue='Station',
    s=100
)

plt.title("Charging Power vs Energy Consumption")
plt.xlabel("Power (kW)")
plt.ylabel("Energy (kWh)")

plt.show()

#  Final Results

print("EV CHARGING STATION FINAL ANALYSIS")
print("----------------------------------")

print("Total Stations:", len(df))

print("Average Charging Power:",
      df['Power_kW'].mean(), "kW")

print("Average Energy Consumption:",
      df['Energy_kWh'].mean(), "kWh")

print("Average Charging Time:",
      df['Charging_Time'].mean(), "Minutes")

print("Average Charging Cost:",
      df['Cost'].mean())

print("----------------------------------")
print("Analysis Completed Successfully!")