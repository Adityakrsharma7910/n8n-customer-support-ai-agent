# 🤖 Customer Support AI Agent | n8n

An AI-powered customer support automation workflow built using **n8n, Groq LLM, and HTTP Request Tools**. This AI Agent understands customer queries and retrieves relevant information about orders, products, and customer accounts using API integrations.

---

## 📸 Workflow Preview

![Customer Support AI Agent Workflow](screenshots/workflow-overview.png)

This workflow uses an AI Agent connected to a Groq Chat Model and three HTTP tools to handle different customer support requests.

---

## 🚀 Features

- **AI-Powered Customer Support:** Understands and responds to customer queries.
- **Order Status Tracking:** Retrieves order information using an Order ID.
- **Customer Information:** Fetches customer account and subscription details.
- **Product Information:** Retrieves product features, pricing, and specifications.
- **Intelligent Tool Selection:** AI Agent selects the appropriate API tool based on the customer's query.
- **Automated Responses:** Provides helpful and professional responses to customers.

---

## ⚙️ Workflow Architecture

The workflow consists of six nodes:

| Node | Description |
|---|---|
| TriggerChat | Receives customer messages through the chat trigger. |
| FeedbackAgent | Processes queries and decides which tool to use. |
| Groq Chat Model | Provides the language model for the AI Agent. |
| ToolGetOrderStatus | Retrieves order status using Order ID. |
| ToolGetCustomerInfo | Retrieves customer account information. |
| ToolGetProductInfo | Retrieves product details and specifications. |

### Workflow Diagram

```text
            Customer
                |
                v
           TriggerChat
                |
                v
          FeedbackAgent
                |
       +--------+--------+
       |        |        |
       v        v        v
    Order    Customer  Product
    Status   Information Information
      API       API       API
       |        |        |
       +--------+--------+
                |
                v
        AI Customer Response
```

---

## 🛠️ Technologies Used

- **n8n** – Workflow Automation
- **Groq** – LLM Provider
- **GPT-OSS-120B** – Chat Model
- **AI Agent** – Intelligent Query Processing
- **HTTP Request Tools** – API Integration
- **REST APIs** – Data Retrieval

---

## 🔄 How It Works

1. A customer sends a message through the chat interface.
2. The TriggerChat node receives the message.
3. The FeedbackAgent analyzes the customer's request.
4. The AI Agent selects the appropriate tool.
5. The selected HTTP tool retrieves the required information from the API.
6. The AI Agent generates a helpful response for the customer.

### Supported Customer Queries

**Order Status**
- "Can you check my order status?"
- "Where is my order?"

**Customer Account**
- "Can you check my subscription details?"
- "I want to know my account information."

**Product Information**
- "Tell me about this product."
- "What are the product features and pricing?"

---

## 📂 Repository Structure

```text
n8n-customer-support-ai-agent/
│
├── README.md
│
├── customer-support-ai-agent-n8n-sanitized.json
│
└── screenshots/
    └── workflow-overview.png
```

---

## 📥 Setup & Installation

Follow these steps to run the workflow in your n8n instance:

**Step 1: Download the Workflow**

Download the JSON workflow file from this repository.

**Step 2: Import into n8n**

- Open your n8n instance.
- Select Import from File.
- Upload the downloaded JSON file.

**Step 3: Configure Groq Credentials**

- Open the Groq Chat Model node.
- Add your own Groq API credentials.
- Select the configured chat model.

**Step 4: Configure API Credentials**

- Open the three HTTP Request Tool nodes.
- Configure the required authentication credentials.
- Review the API endpoint URLs and request parameters.

**Step 5: Configure and Test**

- Replace the assessment ID placeholder if required by your course API.
- Test each API tool individually.
- Open the chat interface and test the complete workflow.

---

## 🔐 Security & Privacy

- No personal API keys or passwords should be uploaded.
- Configure credentials securely inside n8n.
- Do not expose authentication tokens or private webhook URLs.
- Use dummy customer and order information for testing.
- The assessment ID has been replaced with a placeholder in the shared workflow JSON.
- Review all credentials and endpoint configurations before public sharing.

---

## 🎯 Learning Outcomes

Through this project, I explored:

- Building AI Agent workflows using n8n.
- Integrating Groq LLM with an AI Agent.
- Connecting multiple API tools to an AI Agent.
- Understanding HTTP Request Tool integration.
- Automating customer support operations.
- Processing customer queries using AI.

---

## 🔮 Future Improvements

- Add conversation memory.
- Integrate a database for customer information.
- Add better error handling and API response validation.
- Implement human-agent escalation.
- Add more customer support tools.
- Improve response accuracy and monitoring.

---

## 👨‍💻 Author

**Aditya Kumar Sharma**

GitHub: [@Adityakrsharma7910](https://github.com/Adityakrsharma7910)

Explore my other projects and technical work:

**[Visit My GitHub Profile](https://github.com/Adityakrsharma7910)**

---

## 📌 Disclaimer

This project is developed for learning and portfolio purposes. The API endpoints included in the workflow are associated with an n8n learning environment and may require valid course access.

This project is not affiliated with or officially endorsed by n8n or Groq.

---

⭐ If you find this project useful, consider giving this repository a star!
