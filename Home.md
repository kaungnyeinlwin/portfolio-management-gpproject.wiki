# 🐾 Purrtfolio

*Your purr-fect companion for managing stocks with a little extra fluff.*

---

## 📖 Table of Contents
- [About Purrtfolio](#about-purrtfolio)
- [Getting Started](#getting-started)
- [User Guide](#user-guide)
- [Features](#features)
- [Future Features](#future-features)

---

## 🌟 About Purrtfolio

**Purrtfolio** is a playful, pet-themed stock portfolio management app designed for pet owners, animal lovers, and anyone who wants their financial life to feel warm and fuzzy. Instead of cold numbers and intimidating charts, Purrtfolio brings a cozy, friendly vibe to investing.

### 💛 Who It's For
- 🐱 **Pet lovers** who want a softer investing experience  
- 🌱 **Beginners** intimidated by traditional finance apps  
- ✨ **Anyone** who enjoys a sprinkle of cuteness in their daily routines  

### 🎯 Why You'll Love It
Purrtfolio blends **financial clarity** with **warm, pet-friendly charm**, making your investing journey both productive and delightful. Like a loyal companion sitting quietly by your side, Purrtfolio is here to guide you—one paw at a time.

---

## 🚀 Getting Started

### Installation

#### Step 1: Download the Project
```bash
git clone https://github.com/kaungnyeinlwin/portfolio-management-gpproject.git
cd portfolio-management-gpproject/webservice
```

#### Step 2: Build the Application
```bash
mvn clean package
```

#### Step 3: Run Purrtfolio
```bash
java -jar target/spark-hello-1.0-SNAPSHOT-jar-with-dependencies.jar
```

#### Step 4: Open Your Browser
Navigate to: **http://localhost:8080**

### Creating Your First Account

1. **Click "Sign Up"** on the login page
2. **Enter a username** (choose something memorable!)
3. **Create a password** (keep it safe!)
4. **Click "Create Account"**
5. You'll be automatically logged in and redirected to your dashboard

🎉 **Congratulations!** You're now ready to start building your portfolio!

---

## 📱 User Guide

### Understanding Your Dashboard

When you first log in, you'll see your portfolio dashboard with:

- **📊 Total Portfolio Value** - The current worth of all your stocks combined
- **💰 Total Gain/Loss** - How much money you've made (or lost) since purchasing
- **📈 Holdings List** - All the stocks you currently own with:
  - Stock symbol and company name
  - Number of shares owned
  - Purchase price vs. current price
  - Individual gain/loss for each stock

### How to Search for Stocks

1. **Navigate to "Buy Stocks"** from the menu
2. **Use the search bar** at the top
3. **Search by**:
   - Stock symbol (e.g., "AAPL" for Apple)
   - Company name (e.g., "Microsoft")
4. **View results** with real-time prices
5. **Popular stocks** are shown by default if you don't search

### How to Buy Stocks

1. **Search for a stock** you want to buy
2. **Click on the stock** from the search results
3. **Enter the quantity** of shares you want to purchase
4. **Review the total cost** (price × quantity)
5. **Click "Buy"** to complete the purchase
6. **See confirmation** - Your stock is now in your portfolio!

### Viewing Your Portfolio

1. **Go to Dashboard** from the menu
2. **See all your holdings** with current prices
3. **Watch real-time updates** as stock prices change
4. **Monitor your gains/losses** in green (profit) or red (loss)

### Managing Your Account

- **Logout**: Click "Logout" in the menu to end your session
- **Security**: Your portfolio data is automatically saved
- **Privacy**: Each user has their own separate portfolio

---

## ✨ Features

### 📈 Portfolio Tracking
Track all your stock holdings in one beautiful, easy-to-read dashboard. See exactly what you own, how much it's worth, and how your investments are performing.

**What you get:**
- Complete list of all your stocks
- Real-time portfolio value
- Individual stock performance
- Total profit/loss calculation

### 💹 Real-Time Stock Prices
Get live market data powered by the Twelve Data API. Stock prices update automatically so you always know the current value of your investments.

**Features:**
- Live NASDAQ stock prices
- Automatic price updates
- Fallback to cached prices if API is unavailable
- Thousands of stocks available

### 🔍 Stock Search
Search through thousands of NASDAQ stocks by symbol or company name. Find exactly what you're looking for with our fast, intuitive search.

**Search capabilities:**
- Search by stock symbol (AAPL, MSFT, etc.)
- Search by company name (Apple, Microsoft, etc.)
- View popular stocks instantly
- See prices before you buy

### 🛒 Quick Tap-to-Adopt Trading
Buy stocks with just a few clicks. No complicated forms or confusing options - just simple, straightforward purchasing.

**How it works:**
1. Find a stock
2. Enter quantity
3. Click buy
4. Done!

### 🔐 Secure Authentication
Your account and portfolio data are protected with secure login and session management.

**Security features:**
- Password-protected accounts
- Session-based authentication
- Separate portfolios for each user
- Automatic logout for security

### 💾 Automatic Saving
Never worry about losing your data. Your portfolio is automatically saved every time you make a purchase.

**Benefits:**
- No manual saving required
- Data persists between sessions
- Reliable JSON-based storage
- Your portfolio is always up-to-date


### 🌟 Did You Know?

- Stock prices are fetched from real market data
- The app caches prices so it works even if the API is down
- Your portfolio calculates profit/loss automatically
- You can search many different stocks
- The dashboard updates in real-time when you refresh

---

## 💛 Why Purrtfolio?

Investing doesn't have to be scary or complicated. With Purrtfolio, you get:

✨ **Simplicity** - Easy to understand, easy to use  
🐱 **Personality** - A friendly face on your finances  
📊 **Real Data** - Actual market prices and information  
🎯 **Focus** - Just the features you need, nothing overwhelming  
💝 **Care** - Built with love for people who want investing to feel good  

Like a loyal companion sitting quietly by your side, Purrtfolio is here to guide you—one paw at a time.

---

## 🚀 Future Features

We're always working to make Purrtfolio better! Here's what's coming:

### Coming Soon
- 📉 **Sell Stocks** - Ability to sell stocks from your portfolio
- 📊 **Performance Charts** - Visual graphs of your portfolio performance
- 📈 **Stock History** - See how stock prices have changed over time
- 🔔 **Price Alerts** - Get notified when stocks hit certain prices

### Future Plans
- 📧 **Email Notifications** - Stay updated on your portfolio
- 🗄️ **Database Integration** - More robust data storage
- 🔒 **Password Hashing** - Enhanced security
- 📱 **Mobile App** - Purrtfolio on the go
- 🌍 **Multi-Currency** - Support for different currencies

---


**Happy Investing! 🐾📈**

*Made with 💛 by Project Group 5*

