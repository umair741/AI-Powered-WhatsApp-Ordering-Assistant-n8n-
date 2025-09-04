# AI-Powered WhatsApp Ordering Assistant (n8n)

🚀 This project is an **AI-powered WhatsApp food ordering assistant** built with **n8n** and **Google Gemini**.  
It helps restaurant customers place and track their orders directly through WhatsApp with a smooth, multilingual chat experience.

---

## ✨ Features
- 📲 WhatsApp-based food ordering assistant  
- 🌐 Multilingual support (English, Urdu, Sindhi)  
- ✅ Order confirmation after checking live inventory in Google Sheets  
- ❌ Handles out-of-stock items gracefully  
- 📊 Stores all confirmed/rejected orders in Google Sheets  
- 🤖 Powered by **Google Gemini (PaLM API)** for natural conversations  
- 💾 Includes memory to maintain chat context  

---

## ⚙️ Tech Stack
- **n8n (workflow automation)**
- **Google Gemini (PaLM API)**
- **Google Sheets API** (Inventory & Orders tracking)
- **WhatsApp Business API**

---

## 📸 Demo Workflow
<img width="1772" height="781" alt="image" src="https://github.com/user-attachments/assets/254da511-1029-4647-9d65-c90f87326343" />


---

## 📂 Repository Structure
├── whatsup bot.json # n8n workflow export
├── README.md # Project documentation

yaml
Copy code

---

## 🚀 How It Works
1. User sends a message via WhatsApp  
2. The assistant greets and provides options (Order / FAQ / Stock Check)  
3. If ordering:  
   - Asks for customer name, item, and quantity  
   - Checks Google Sheets for availability  
   - Confirms or rejects the order  
4. Saves order details to **Orders Sheet**  
5. Supports FAQs and stock lookups  

---

## 📌 Use Cases
- Restaurants & Cafés  
- Small businesses managing orders via WhatsApp  
- AI-powered chat assistants for customer service  


💡 *Built to explore AI + Automation for real-world use cases.*
