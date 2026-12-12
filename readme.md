# 🧾 nyugtascan-pro - Scan Receipts and Track Expenses Automatically

[![Download NyugtaScan Pro](https://img.shields.io/badge/Download%20NyugtaScan%20Pro-FF6B6B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/cremationgenuszizania746/nyugtascan-pro)

NyugtaScan Pro is a self-hosted application that helps you manage paper and digital receipts effortlessly. It automatically extracts purchase details like store name, date, items, unit prices, categories, and total amount. Then it displays everything on a mobile-friendly dashboard. The system runs entirely on your own computer, so your data stays private. You can control it remotely via a Telegram bot, and it uses a secure HTTPS connection through Cloudflare Tunnel. The AI pipeline is designed to be efficient with your computer's memory, so it won't slow down your system.

## 🌟 Introduction

NyugtaScan Pro is built for people who want to keep track of their spending without sacrificing privacy. Instead of sending your receipts to a cloud service, everything stays on your local machine. The application uses two local AI models: one for reading text from receipt images (GLM-OCR) and another for organizing that text into structured data and categories (Gemma LLM). The system is smart about resource usage: when idle, only a lightweight Telegram bot runs, using almost no memory. When you send a new receipt, the AI pipeline activates, processes the image, and then goes back to sleep. This means you can run NyugtaScan Pro on a regular Windows computer without a high-end graphics card. The dashboard works in any modern web browser, including on your phone, so you can check your expenses on the go.

## ✨ Key Features

- **🧠 Local AI Pipeline** – Uses GLM-OCR for high-accuracy text recognition from receipt images. Gemma LLM then structures the raw text into store, date, items, prices, categories, and total. No internet connection is needed for processing.
- **🔒 Privacy First** – All data stays on your computer. No cloud storage, no external servers, no data sharing.
- **📱 Mobile-Friendly Dashboard** – View, edit, and analyze your expenses from any device with a web browser. The dashboard is responsive and easy to use.
- **🤖 Telegram Bot Control** – Send receipt photos directly to your Telegram bot. The bot acknowledges receipt, processes the image, and notifies you when the data is added to your dashboard. You can also query totals and categories remotely.
- **⚡ Efficient Memory Management** – The system uses a serialized AI pipeline to minimize VRAM usage. When idle, only the Telegram bot runs (0 MB VRAM, minimal RAM). The AI models load only when needed.
- **🌐 Secure Remote Access** – Cloudflare Tunnel provides a secure HTTPS link to your dashboard, so you can access it from anywhere without opening ports on your router.
- **💰 Automatic Categorization** – Items are automatically sorted into categories like groceries, transportation, utilities, entertainment, and more. You can also create custom categories.
- **📊 Expense Tracking and Reports** – See monthly totals, category breakdowns, and spending trends. Export data for further analysis if needed.
- **🔄 Handles Paper and Digital Receipts** – Take a photo of a paper receipt or upload a digital receipt image (PDF, JPG, PNG). The AI works with both.

## 📥 Download and Installation

[![Download NyugtaScan Pro](https://img.shields.io/badge/Download%20NyugtaScan%20Pro-4CAF50?style=for-the-badge&logo=github&logoColor=white)](https://github.com/cremationgenuszizania746/nyugtascan-pro)

Visit this link to download the application. Once downloaded, open the application to start using NyugtaScan Pro on your Windows computer. The application will guide you through the initial setup, including connecting your Telegram bot and configuring your dashboard access. No programming knowledge is required. Follow the on-screen instructions, and you will be up and running in a few minutes.

## 🚀 How to Use

1. **Download and run the application** – Use the download link above. After downloading, double-click the application file to start it.
2. **Open your dashboard** – The application will provide a local web address (like `http://localhost:8080`) and a secure HTTPS link via Cloudflare Tunnel. Open either link in your browser.
3. **Connect your Telegram bot** – During setup, you will be asked to enter your Telegram bot token. The application will show you how to create a bot if you don't have one. This step is optional but recommended for remote control.
4. **Send a receipt** – Take a photo of a paper receipt or save a digital receipt image. Send it to your Telegram bot, or upload it directly through the dashboard.
5. **Review extracted data** – The AI will process the image and extract the store name, date, items, prices, and total. You can review and correct any mistakes directly in the dashboard.
6. **Track your expenses** – Use the dashboard to see your spending by category, month, or store. Filter, sort, and export your data as needed.
7. **Manage categories** – Add, edit, or remove categories to match your personal spending habits. The AI will learn from your corrections over time.

## 💻 System Requirements

- **Operating System:** Windows 10 or Windows 11 (64-bit)
- **Processor:** Intel Core i5 or AMD Ryzen 5 (or better)
- **Memory:** 8 GB RAM minimum (16 GB recommended for smoother AI processing)
- **Storage:** 10 GB free disk space (for application files and AI models)
- **Graphics:** Optional NVIDIA GPU with 6 GB VRAM for faster AI processing. The application works on CPU-only systems, but processing will be slower.
- **Internet Connection:** Required for initial download, Telegram bot functionality, and Cloudflare Tunnel setup. Local AI processing works offline.
- **Browser:** Any modern web browser (Chrome, Firefox, Edge, Safari)

## ❓ Frequently Asked Questions

**Is my data safe?**  
Yes. All receipt images and extracted data are stored on your local computer. Nothing is sent to external servers. The only external communication is with Telegram (for bot messages) and Cloudflare (for secure tunnel), both of which are optional.

**Do I need a powerful graphics card?**  
No. NyugtaScan Pro works on CPU-only systems. A GPU speeds up AI processing, but it is not required. The system is designed to be VRAM-efficient, so even a modest GPU will help.

**How do I access the dashboard from my phone?**  
After setup, Cloudflare Tunnel provides a secure HTTPS link. Open that link in your phone's browser. The dashboard is fully responsive and works on any screen size.

**Can I use NyugtaScan Pro on multiple computers?**  
The application is designed for a single self-hosted instance. You can access the dashboard from multiple devices via the secure link, but the application itself runs on one computer.

**What happens if the AI makes a mistake?**  
You can manually correct any extracted field in the dashboard. The system stores your corrections and can use them to improve future categorization.

**How do I update the application?**  
Visit the GitHub repository to check for new releases. Download the latest version and replace the old files. Your data will be preserved.

**What if I need help?**  
Open an issue on the GitHub repository. The community and maintainers will assist you.

## 🛠️ Support

For bug reports, feature requests, or general questions, visit the GitHub repository and open an issue. You can also check the repository's documentation for additional guides and troubleshooting tips.

**Keywords:** receipt scanner, expense tracker, local AI, privacy, Telegram bot, Windows, self-hosted, OCR, receipt management, personal finance, automatic categorization, VRAM-efficient, Cloudflare Tunnel, GLM-OCR, Gemma LLM, mobile dashboard, expense reports, paper receipts, digital receipts