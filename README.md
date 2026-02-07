# 📱 Yangon Tech Market

A minimalist, high-performance web application designed for browsing tech inventory. This project features a cloud-synced Admin Panel, real-time search, and a responsive spec-sheet layout.



## 🚀 Features

* **Real-time Cloud Sync:** Powered by Firebase Realtime Database. Add a product on one device and see it update instantly on all others.
* **Secure Admin Panel:** Protected via custom credentials (**Yeyead/Yeyeps**) for inventory management.
* **Advanced Specs:** Track 7 specific categories: CPU, RAM, Display, Storage, Graphics, Photo, and Price.
* **Live Search:** Instantly filter products by name or hardware specifications.
* **Responsive UI:** Optimized for both mobile and desktop browsing with an "Apple-style" minimalist aesthetic.

## 🛠️ Tech Stack

* **Frontend:** HTML5, CSS3 (Flexbox/Grid), JavaScript (ES6+)
* **Database:** Firebase Realtime Database (v10 SDK)
* **Fonts:** Inter via Google Fonts

---

## ⚙️ Installation & Setup

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/YOUR_USERNAME/yangon-tech-market.git](https://github.com/YOUR_USERNAME/yangon-tech-market.git)
    ```
2.  **Firebase Setup:**
    * Create a project at [Firebase Console](https://console.firebase.google.com/).
    * Enable **Realtime Database** and set rules to `true` for testing.
    * Copy your `firebaseConfig` into the `<script type="module">` section of `index.html`.
3.  **Run Locally:**
    Simply open `index.html` in any modern web browser.

---

## 📸 Screenshots

| Welcome Screen | Market Grid | Admin Panel |
| :--- | :--- | :--- |
| ![Welcome](https://via.placeholder.com/200x400?text=Welcome+Page) | ![Grid](https://via.placeholder.com/200x400?text=Product+Grid) | ![Admin](https://via.placeholder.com/200x400?text=Admin+Panel) |

---

## 🔐 Admin Credentials

To access the management side, click the **Admin** button in the header:
* **Username:** `Yeyead`
* **Password:** `Yeyeps`

## 📄 License

This project is open-source and available under the MIT License.
