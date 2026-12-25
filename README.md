![Screenshot]([screenshot.png](https://github.com/rebin-coder/zues-shop-crypto/blob/main/IMG_2770.jpeg))
# ⚡ Zues Shop - Crypto Exchange Interface

A sleek, ultra-dark responsive web interface designed for showcasing digital assets and handling direct cryptocurrency order requests via Telegram. Built cleanly as a single-file frontend project using **HTML5, CSS3, and Vanilla JavaScript**.

## ✨ Features

* **Ultra-Dark Modern UI:** Designed with a high-contrast dark theme (`#09090b`), neon cyan gradients, smooth hover animations, and responsive CSS Grid layout.
* **Crypto Asset Cards:** Ready-to-use showcase cards for popular cryptocurrencies including **Monero (XMR)**, **Solana (SOL)**, and **Litecoin (LTC)**.
* **Dynamic Order Modal:** Clicking **Order** opens a glassmorphism popup form where users can enter their amount, choose a blockchain network (`Native`, `TRC-20`, `ERC-20`, `BEP-20`), and input their wallet address.
* **Direct Telegram Integration:** Automatically formats the order details into a clean pre-filled message and redirects the user straight to Telegram (`@i4m_zues`) without needing a backend server.
* **SEO & Social Ready:** Includes standard Meta tags and Open Graph tags for better link previews when shared on Telegram or Discord.

## 🚀 How to Use / Customize

1. Clone or download this repository.
2. Open `index.html` in any code editor.
3. To change the destination Telegram account, update this line in the `<script>` section:
   ```javascript
   const telegramUsername = "your_username";
