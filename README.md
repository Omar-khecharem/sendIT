# 🛡️ Information Systems Analysis: Web Form and Client-Server Communication Protocols

## 📌 Project Overview
This project was developed within a **strictly academic and educational framework**. It serves as a practical case study designed to analyze how modern web applications handle user input, collect system metadata (*browser fingerprinting*), and interact with third-party APIs.

The primary objective is to model a data transmission workflow and study asynchronous transfer mechanisms (AJAX) to raise awareness about cybersecurity best practices and secure web development.

---

## 🛠️ Technical Stack & Dependencies

The project relies on a lightweight architecture executed exclusively on the client-side (*Front-end*):

| Technology / Library | Version / Source | Implementation / Role |
| :--- | :--- | :--- |
| **HTML5** | W3C Standard | Semantic structuring of the login interface. |
| **Tailwind CSS** | CDN Script | Responsive styling and user interface design. |
| **JavaScript (ES6+)** | Native | DOM manipulation and event interception logic. |
| **Axios** | v1.6.7 (CDN) | Promise-based HTTP client for asynchronous requests. |
| **Ipify API** | External Service | Network geolocation service to fetch the client's public IP. |
| **Telegram Bot API** | HTTPS REST API | Communication gateway used to transmit activity reports. |

---

## 🧠 Operational Workflow (Architecture)

Upon form submission, the script intercepts the browser's default behavior to orchestrate data collection and transmission:

```text
[User] ── Enters Credentials ──> 📥 [Form Submission]
                                          │
                                   (e.preventDefault)
                                          │
                                          ▼
                               🌐 [API Call: Ipify]
                               (Fetch Public IP Address)
                                          │
                                          ▼
                               📊 [Metadata Collection]
                               (Browser, OS, Resolution)
                                          │
                                          ▼
                               🚀 [POST Request: Axios]
                               (Encrypted HTTPS Send to Telegram)
