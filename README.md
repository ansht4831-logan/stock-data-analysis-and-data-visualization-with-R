📊 Stock Data Analysis and Visualization in R
📌 Project Overview

This project focuses on analyzing historical stock market data using R programming and creating meaningful visualizations to identify trends, patterns, and insights.

The main objective is to apply data cleaning, transformation, and visualization techniques to understand stock price movements and technical indicators.

🎯 Objectives

Import and clean stock market data

Perform exploratory data analysis (EDA)

Calculate moving averages and trends

Visualize stock price movements

Identify patterns for better decision-making

🛠️ Tools & Libraries Used

R

ggplot2 – Data visualization

dplyr – Data manipulation

quantmod – Financial data handling

tidyverse – Data processing

zoo – Moving averages

📂 Dataset

The dataset contains:

Date

Open Price

High Price

Low Price

Close Price

Volume

Data can be imported from:

CSV file

Yahoo Finance (using quantmod)

📈 Key Analysis Performed
1️⃣ Stock Price Trend Analysis

Line chart of closing prices over time

Identifying upward/downward trends

2️⃣ Moving Average Analysis

20-day Moving Average

50-day Moving Average

Trend comparison

3️⃣ Volume Analysis

Volume distribution

Volume vs Price movement

📊 Sample Visualization
Closing Price Trend
4
💻 Sample R Code
# Load Libraries
library(quantmod)
library(ggplot2)
library(dplyr)

# Get Stock Data
getSymbols("AAPL", src = "yahoo")

# Convert to Data Frame
data <- data.frame(Date = index(AAPL), coredata(AAPL))

# Rename columns
colnames(data) <- c("Date","Open","High","Low","Close","Volume","Adjusted")

# Calculate 20-Day Moving Average
data$MA20 <- zoo::rollmean(data$Close, 20, fill = NA)

# Plot Closing Price and Moving Average
ggplot(data, aes(x = Date)) +
  geom_line(aes(y = Close), color = "blue") +
  geom_line(aes(y = MA20), color = "red") +
  ggtitle("Stock Price with 20-Day Moving Average")
📌 Insights

Moving averages help identify trend direction

Price crossing above MA may indicate bullish signal

Volume spikes often indicate strong market activity
