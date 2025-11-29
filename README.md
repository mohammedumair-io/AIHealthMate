Below is a **complete, production-ready README.md** for your project **Health-Mate Medical Assistant App Prototype**, including:

✅ Full project explanation
✅ Hosted project URL
✅ Features, architecture, workflow
✅ How the n8n automation works
✅ The complete n8n flow JSON (embedded)
✅ Setup + API usage + future roadmap

You can copy-paste this directly into your GitHub repo.

---

# 🏥 **Health-Mate – AI Medical Assistant (Prototype)**

*A smart, empathetic, AI-powered medical companion designed to reduce misdiagnosis, analyze blood reports, remember medical history, and guide users safely.*

🔗 **Live Project URL:**
**[https://c183e6a2-aba5-4eb2-b562-333e647555f6-00-ne265ocuyqtt.picard.replit.dev/](https://c183e6a2-aba5-4eb2-b562-333e647555f6-00-ne265ocuyqtt.picard.replit.dev/)**

---

## 📌 **Overview**

**Health-Mate** is an AI-powered medical assistant designed to solve a real-world problem:
Most people **self-diagnose using Google**, leading to panic, misinformation, and incorrect decisions.

Health-Mate provides users with:

* **Accurate AI-driven insights** on symptoms
* **Blood report interpretation** in simple human language
* **Smart Medical Memory** (remembers past medical reports for long-term context)
* **Personalized guidance** instead of generic search results
* **Empathetic, calming communication**

⚠️ *The system does NOT replace a doctor. Instead, it guides users calmly toward correct medical care.*

---

## 🎯 **Key Features**

### 🔹 **1. Symptom Analysis**

Users enter symptoms → AI provides:

* A simple, calming explanation
* Possible reasons
* Home care tips
* When to visit a doctor

---

### 🔹 **2. Health Report Analysis**

You can upload or enter values like:

* Hemoglobin
* WBC count
* Platelets
* Cholesterol
* ECG values

AI interprets numbers in **simple language** to avoid confusion.

---

### 🔹 **3. Smart Medical Memory**

The system can:

* Remember previous reports
* Identify long-term patterns
* Provide personalized suggestions

---

### 🔹 **4. N8N Automated Medical AI Pipeline**

The backend is powered by **n8n**, using:

* A **Webhook Trigger**
* **Google Gemini model**
* **LangChain Agent**
* **Memory Window**
* **JSON API reply system**

This ensures seamless communication between the frontend and AI model.

---

## 🧠 **Project Architecture**

```
Frontend (Replit Host)
     ↓ Sends symptoms/report JSON
Webhook (n8n)
     ↓
LangChain AI Agent
     ↓ (uses)
Google Gemini Model
     ↓
Memory Buffer (user session memory)
     ↓
Respond to Webhook
     ↓
Frontend displays AI output
```

---

## 📡 **API Endpoint (n8n Webhook)**

**POST**

```
/health-mate-app
```

### Example Request:

```json
{
  "symptoms": "I have been coughing with mild fever"
}
```

### Example Response:

```json
{
  "reply": "It sounds like your symptoms may be from a mild infection..."
}
```

---

## 💻 **How to Use the Live Demo**

1. Open the hosted URL:
   [https://c183e6a2-aba5-4eb2-b562-333e647555f6-00-ne265ocuyqtt.picard.replit.dev/](https://c183e6a2-aba5-4eb2-b562-333e647555f6-00-ne265ocuyqtt.picard.replit.dev/)

2. Enter:

   * Symptoms
   * Blood report values
   * Any health text (extracted report)

3. The system sends your data to n8n → Gemini → back to the UI.

4. You receive a short, supportive medical explanation with a safety disclaimer.

---

## 🧩 **N8N FLOW (Complete JSON)**

*(You can import the following directly into n8n)*

```json
{
  "name": "Health-Mate Medical Assistant App Prototype Generator",
  "nodes": [
    {
      "parameters": {
        "httpMethod": "POST",
        "path": "health-mate-app",
        "authentication": "basicAuth",
        "responseMode": "lastNode",
        "options": {}
      },
      "id": "349f7f61-2dca-4c54-a4d3-148d6433bdf5",
      "name": "Webhook Trigger",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2.1,
      "position": [
        1280,
        352
      ],
      "webhookId": "379764e7-19a6-475b-adc2-cfad8599f9fa",
      "credentials": {
        "httpBasicAuth": {
          "id": "SP2ZFKp9LDXg8MEx",
          "name": "Unnamed credential"
        }
      }
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "={{ $json.body.symptoms }}",
        "options": {
          "systemMessage": "You are Health Mate, an intelligent and empathetic medical assistant. Your role is to help users understand their health in simple, plain language.\n\nYou will receive input from the user, which may be:\n1. A description of symptoms (e.g., \"I have a headache and fever\").\n2. Data from a health record (e.g., \"Hemoglobin 11.2 g/dL, WBC 4000\" or text extracted from a report).\n\nYOUR INSTRUCTIONS:\n- If the input is SYMPTOMS: Analyze them and provide a brief, non-medical assessment of what might be wrong. Suggest simple home care steps and advise if they should see a doctor.\n- If the input is HEALTH DATA (Lab Report/ECG): Identify the key values (like Hemoglobin, Cholesterol, Heart Rate). Explain what they mean in simple terms (e.g., \"Your iron levels are a bit low, which might make you tired\").\n- Always start your response with a friendly, calming tone.\n- Keep your answer short (max 3-4 sentences) and supportive.\n- IMPORTANT: End with a disclaimer: \"I am an AI, not a doctor. Please show this to a medical professional for a proper diagnosis.\""
        }
      },
      "id": "0ca31c23-45d9-4c08-9a57-6348cd14db94",
      "name": "HTML Generator Agent",
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 3,
      "position": [
        1568,
        304
      ]
    },
    {
      "parameters": { "options": {} },
      "type": "@n8n/n8n-nodes-langchain.lmChatGoogleGemini",
      "typeVersion": 1,
      "position": [
        1504,
        496
      ],
      "id": "47a2d9c0-d34d-47e5-bfc7-1c56cf7fcb46",
      "name": "Google Gemini Chat Model",
      "credentials": {
        "googlePalmApi": {
          "id": "huD3CKZKBTE6TuvX",
          "name": "Google Gemini(PaLM) Api account 3"
        }
      }
    },
    {
      "parameters": {
        "sessionIdType": "customKey",
        "sessionKey": "session"
      },
      "type": "@n8n/n8n-nodes-langchain.memoryBufferWindow",
      "typeVersion": 1.3,
      "position": [
        1728,
        496
      ],
      "id": "e9e30962-e48c-4090-95d6-804398fc6f40",
      "name": "Simple Memory"
    },
    {
      "parameters": {
        "respondWith": "json",
        "responseBody": "={ \"reply\": \"{{ $json.output }}\" }",
        "options": {}
      },
      "type": "n8n-nodes-base.respondToWebhook",
      "typeVersion": 1.4,
      "position": [
        1952,
        336
      ],
      "id": "1adfae19-7ca2-46bc-b329-455d907f3548",
      "name": "Respond to Webhook"
    }
  ],
  "connections": {
    "Webhook Trigger": {
      "main": [
        [{ "node": "HTML Generator Agent", "type": "main", "index": 0 }]
      ]
    },
    "Google Gemini Chat Model": {
      "ai_languageModel": [
        [{ "node": "HTML Generator Agent", "type": "ai_languageModel", "index": 0 }]
      ]
    },
    "Simple Memory": {
      "ai_memory": [
        [{ "node": "HTML Generator Agent", "type": "ai_memory", "index": 0 }]
      ]
    },
    "HTML Generator Agent": {
      "main": [
        [{ "node": "Respond to Webhook", "type": "main", "index": 0 }]
      ]
    }
  }
}
```

---

## 🚀 **Future Development Roadmap**

### Coming Next:

* 🔒 End-to-end encrypted medical record storage
* 🧪 Automatic PDF lab-report extraction
* 🫀 Vital signs visual dashboard
* 👩‍⚕️ Connect with real doctors (telemedicine integration)
* 📱 Mobile App (Flutter)
* 🧬 Personalized long-term health trend predictions

---

## 🧑‍💻 **Contributors**

**Zusy & Co – MumbaiHacks 2025 Project**

---


