# ☕ Coffee Shop Order Assistant

An AI-powered conversational assistant built with **LangChain** and **Groq** (`openai/gpt-oss-20b`) that answers customer inquiries about menu pricing and store hours, validates customer orders using **Pydantic**, and automatically logs confirmed orders into **Google Sheets**.

---

## ✨ Features

* **Conversational Memory:** Maintains chat history across turns so customers can naturally ask follow-up questions or provide missing order details.
* **Bilingual Support:** Responds concisely (under 60 words) in **English** or **Telugu**, matching the customer's language.
* **Tool Calling & Guardrails:**
  * `get_price`: Dynamically calculates drink totals in Rupees (₹) from the official menu without hallucinating prices.
  * `is_open`: Checks accurate daily operating hours.
  * `log_order`: Validates order inputs (`name`, `item`, `qty`, `date`) via Pydantic before appending rows to Google Sheets.
* **Google Sheets Integration:** Automatically creates and updates a `"Coffee Shop Orders"` spreadsheet via `gspread`.

---

## 📋 Menu & Store Hours

### Menu
| Drink | Price (INR) |
| :--- | :--- |
| Espresso | ₹120 |
| Cappuccino | ₹180 |
| Latte | ₹200 |
| Cold Coffee | ₹220 |

### Operating Hours
* **Monday – Saturday:** 9:00 AM – 8:00 PM
* **Sunday:** 10:00 AM – 6:00 PM

---

## 🚀 Getting Started (Google Colab)

This project is designed to run smoothly in **Google Colab**.

### 1. Prerequisites
1. **Groq API Key:** Obtain an API key from the [Groq Console](https://console.groq.com/).
2. **Colab Secrets:** Open your Colab notebook, click the **🔑 Secrets** icon in the left sidebar, and add a new secret:
   * **Name:** `GROQ_API_KEY`
   * **Value:** `<your-groq-api-key>`
   * Toggle **Notebook access** ON.
3. **Google Account:** Needed to authenticate Google Drive/Sheets access when prompted.

### 2. Installation & Setup
Run the first cell in the notebook to install dependencies (`langchain`, `langchain-groq`, `gspread`), authenticate your Google account, and initialize the Google Sheet:

```python
!pip install -q langchain langchain-groq gspread
```

> **Note on Google Sheets:** The setup cell runs `gc.create("Coffee Shop Orders")` to create a new sheet on your first run. On subsequent runs, replace that line with `gc.open("Coffee Shop Orders")` to append to the existing spreadsheet instead of creating duplicates.

---

## 🛠️ Project Structure

1. **Cell 1 – Environment & Google Sheets Setup:** Installs packages, loads `GROQ_API_KEY`, initializes `ChatGroq`, authenticates Google Colab, and sets up the `"Coffee Shop Orders"` sheet with headers (`name`, `item`, `qty`, `pickup_time`, `total`).
2. **Cell 2 – Data & Schema Definitions:** Defines `MENU`, `HOURS`, and the `Order` Pydantic model for strict input validation.
3. **Cell 3 – Agent Tools:** Defines `@tool` functions (`get_price`, `is_open`, `log_order`) that the LLM invokes during conversation.
4. **Cell 4 – Agent & Chat Loop:** Configures the system prompt, initializes the LangChain agent with `create_agent`, and provides a `chat(text)` helper function with conversation history.

---

## 💬 Example Usage

```python
print(chat("Are you open on friday? How much are 4 cappuccinos?"))
# -> Yes, we’re open on Friday from 9 am to 8 pm. Four cappuccinos will cost you Rs 720. Let me know your name and pickup time, and I’ll log the order for you!

print(chat("I'm Siddu. Please order 2 cold coffee for 6 Dec at 10 am."))
# -> ✅ Order confirmed! 2 cold coffee for Siddu on 6 Dec at 10 am – total Rs 440. See you then!

print(chat("What coffees do you have on the menu?"))
# -> We offer four tasty options: Espresso, Cappuccino, Latte, Cold coffee. Let me know which one you’d like!
```

---

## 📄 Logged Sheet Format

Every confirmed order appends a new row to **Sheet1** of **Coffee Shop Orders**:

| name | item | qty | pickup_time | total |
| :--- | :--- | :--- | :--- | :--- |
| Siddu | cold coffee | 2 | 6 Dec at 10 am | 440 |
