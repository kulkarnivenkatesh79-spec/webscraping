# 🛒 Amazon Product Price Tracker — Web Scraping

A Python-based web scraping project that automatically tracks the price of an Amazon product, logs data to a CSV file, and sends an email alert when the price drops below a target threshold.

---

## 📌 Project Overview

This project scrapes the product title and price of a specific Amazon listing using **BeautifulSoup** and **Requests**, stores the data with timestamps in a CSV file, and runs daily to monitor price changes. An automated email notification is triggered when the price falls below ₹300.

---

## 🚀 Features

- ✅ Scrapes product **title** and **price** from Amazon India
- ✅ Logs data with **date stamps** into a CSV file
- ✅ Runs on a **daily automated loop** (every 24 hours)
- ✅ Sends **email alerts** via Gmail SMTP when price drops below target
- ✅ Data stored and analyzed using **Pandas**

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core programming language |
| BeautifulSoup4 | HTML parsing & web scraping |
| Requests | HTTP requests to Amazon |
| Pandas | Data reading & analysis |
| CSV | Data logging |
| smtplib | Email notification |
| datetime | Timestamping entries |

---

## 📁 Project Structure

```
webscraping/
│
├── Amazon_web_scraping.ipynb   # Jupyter Notebook with full code
├── webscraper.csv              # CSV file storing scraped price data
└── README.md                   # Project documentation
```

---

## ▶️ How to Run

### 1. Install dependencies
```bash
pip install requests beautifulsoup4 pandas
```

### 2. Open the notebook
```bash
jupyter notebook Amazon_web_scraping.ipynb
```

### 3. Run all cells
The script will:
- Scrape the Amazon product page
- Extract title and price
- Append data to `webscraper.csv`
- Loop every 24 hours and send email alerts when price < ₹300

---

## 📊 Sample Output (webscraper.csv)

| Title | Price | Date |
|-------|-------|------|
| Aaramkhor Mathematics Maths T-Shirt... | 499 | 2026-04-20 |

---

## 📧 Email Alert Setup

The `send_mail()` function uses Gmail SMTP to send an alert when the price drops below the target. Update the credentials in the notebook with your own Gmail app password.

---

## 👤 Author

**Venkatesh Kulkarni**  
B.E. Electronics and Communication Engineering, BMSCE Bengaluru  
[LinkedIn](https://www.linkedin.com/in/venkatesh-kulkarni-8819ab335/) | [GitHub](https://github.com/kulkarnivenkatesh79-spec)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
