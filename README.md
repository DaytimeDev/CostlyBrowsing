# 💰 CostlyBrowsing

## *The Browser Extension That Makes the Internet Actually Cost Something (Your Time and Dignity)*

---

Ever thought browsing was *too easy*? That you could just... click on any link and go anywhere? Well, those days are over, friend. Welcome to **CostlyBrowsing** - the Chrome extension that holds your entire internet experience hostage until you pay tribute to a cat. Yes, a cat.

![Example Of Locking](https://i.ibb.co/pjjvS3yr/image.png)

---

## 🎯 What Is This Madness?

CostlyBrowsing is a Chrome extension that blocks *every single website* by default. Want to visit Reddit? Locked. Need to check your email? Locked. Trying to do actual work? Sorry, locked. 

The only way to unlock websites is by earning coins... and the only way to earn coins is by staring at a picture of a cat. We're not kidding. There's literally a page where coins spawn while you gaze upon feline majesty. It's simultaneously the best and worst productivity tool ever created.

---

## 📦 Installation Guide

### Prerequisites
- Google Chrome (or any Chromium-based browser like Edge, Brave, etc.)
- A sense of humor (mandatory)
- Low expectations for productivity (recommended)

### Steps to Install

1. **Download the Extension**
   - Go to the [Releases page](https://github.com/DaytimeDev/CostlyBrowsing/releases)
   - Download the latest release ZIP file (e.g., `V1.0.zip`)
   - Extract the ZIP file to a folder on your computer

2. **Open Chrome Extensions Page**
   - Open Chrome and navigate to `chrome://extensions/`
   - Or click the menu (⋮) → More Tools → Extensions

3. **Enable Developer Mode**
   - Toggle the "Developer mode" switch in the top-right corner

4. **Load the Extension**
   - Click "Load unpacked"
   - Navigate to the extracted `CostlyBrowsing` folder and select it
   - The extension should now appear in your extensions list

5. **Witness the Carnage**
   - Try to visit any website. Go ahead, we'll wait.
   - Enjoy your new coin-based economy!

---

## 🎮 How It Works

### The Coin Economy

When you first install CostlyBrowsing, you start with 100 coins. Seems generous, right? Wrong. Each website costs 20 coins to unlock permanently, so you can afford exactly 5 websites before you're broke.

### The Workflow (aka Your New Reality)

1. **Navigate to Any Website** → Gets immediately blocked
2. **See the Lock Screen** → Displays the blocked domain and unlock cost (20 coins)
3. **Panic** → Realize you can't access anything
4. **Click "Earn More Coins"** → Opens the sacred cat viewing page
5. **Stare at the Cat** → Coins spawn at a rate of 1 per second
6. **Accumulate Wealth** → Wait until you have enough coins
7. **Unlock the Website** → Return to the blocked page and click "Unlock"
8. **Repeat** → Because you'll run out of coins again soon

### Technical Details (for the nerds)

- **Manifest Version**: 3 (we're modern like that)
- **Permissions**: `tabs`, `webNavigation`, `storage`, and `<all_urls>` (yes, ALL of them)
- **Background Service Worker**: Monitors navigation and redirects to the lock page
- **Local Storage**: Tracks your coins and whitelisted domains
- **Cat Picture**: Generates 1 coin per second of adoration

The extension uses Chrome's `webNavigation` API to intercept every page load, checks if the domain is in your allowed list, and if not, redirects you to the lock screen. The coin-earning mechanism is a simple interval that spawns animated coin elements while you bask in the glory of the cat.

---

## ✨ Features

- 🔒 **Blocks Everything**: All domains are locked by default
- 💰 **Coin System**: Earn currency by looking at a cat (the only ethical crypto)
- 🐱 **Cat Tax**: You must pay tribute to proceed (coins spawn at 1/second)
- 🌐 **Permanent Unlocks**: Once you unlock a domain, it stays unlocked (phew)
- 💾 **Persistent Storage**: Your coins and unlocked domains are saved
- 🎨 **Beautiful UI**: Gradient backgrounds and smooth animations
- 😭 **Existential Crisis**: Included free of charge

---

## ⚠️ Important Disclaimer

**This is a joke extension. A prank. A gag. Do NOT install this on someone else's computer without their explicit permission.** 

While it's hilarious to watch someone try to use their browser and fail miserably, it's also mean. Use responsibly, and only on your own machine or with full consent from others. We are not responsible for any friendships ruined, productivity lost, or existential questions raised by this extension.

Also, the cat in the photos belongs to the original developer. Please appreciate the cat responsibly.

---

## 🤝 Contributing

Found a bug? Want to make the experience even more ridiculous? Pull requests are welcome! Just remember: the goal is to make browsing hilariously inconvenient, not actually malicious.

---

## 📝 Credits

- **Original Developer**: [DaytimeDev](https://github.com/DaytimeDev)
- **Cat Model**: India the Cat (unpaid, but compensated in treats)
- **README Enhancement**: Partially written by an AI assistant (Claude) because even AI thinks this is hilarious
- **Inspiration**: Every overly-complicated CAPTCHA ever created

---

## 📜 License

This project is licensed under the MIT License - see the LICENSE file for details. Use it, fork it, modify it, just don't blame us when your browser becomes unusable.

---

*Remember: The internet was free, but now it costs coins. And coins cost time. And time is staring at a cat. This is the future we chose.*