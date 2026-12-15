# 🤖 Customer Support AI Agent | n8n

An AI-powered customer support automation workflow built using **n8n, Groq LLM, and HTTP Request Tools**.

This project uses an AI Agent to understand customer queries and retrieve relevant information about orders, products, and customer accounts through API integrations.

## 📸 Workflow Preview

![Customer Support AI Agent Workflow](feedback-agent-github-preview.png)


*Complete n8n workflow showing the Chat Trigger, AI Agent, Groq Chat Model, and three customer support tools.*

## 🚀 Features

- **AI-Powered Customer Support:** Understands and processes customer queries.
- **Order Status Tracking:** Retrieves order information using an Order ID.
- **Customer Information:** Fetches customer account information.
- **Product Information:** Retrieves product details.
- **Intelligent Tool Selection:** Selects the appropriate tool according to the customer's query.
- **Automated Responses:** Generates helpful and professional responses.
- **API Integration:** Connects external APIs through HTTP Request Tools.

## ⚙️ Workflow Architecture

The workflow consists of six nodes:

| Node | Description |
|---|---|
| `TriggerChat` | Receives customer messages through the chat interface. |
| `FeedbackAgent` | Processes queries and selects the appropriate tool. |
| `Groq Chat Model` | Provides the language model for the AI Agent. |
| `ToolGetProductInfo` | Retrieves product information. |
| `ToolGetCustomerInfo` | Retrieves customer information. |
| `ToolGetOrderStatus` | Retrieves order status. |

### Workflow Diagram

```mermaid
flowchart TD
    A[Customer] --> B[TriggerChat]
    B --> C[FeedbackAgent]
    D[Groq Chat Model] -.-> C
    C --> E[ToolGetProductInfo]
    C --> F[ToolGetCustomerInfo]
    C --> G[ToolGetOrderStatus]
    E --> H[Customer Response]
    F --> H
    G --> H
```

## 🛠️ Technologies Used

- **n8n** – Workflow Automation
- **Groq** – LLM Provider
- **GPT-OSS-120B** – Chat Model
- **AI Agent** – Intelligent Query Processing
- **HTTP Request Tools** – API Integration
- **REST APIs** – Data Retrieval

## 🔄 How It Works

1. A customer sends a message through the chat interface.
2. The `TriggerChat` node receives the message.
3. The `FeedbackAgent` analyzes the customer's request.
4. The AI Agent selects the appropriate tool.
5. The selected HTTP Request Tool retrieves the required information from its API.
6. The AI Agent uses the retrieved information to generate a response.

### Example Customer Queries

**Order Status**
- "Can you check my order status?"
- "Where is my order?"

**Customer Information**
- "Can you check my account information?"
- "I want to know my customer details."

**Product Information**
- "Tell me about this product."
- "What are the product details?"

## 📂 Repository Structure

```text
n8n-customer-support-ai-agent/
│
├── README.md
├── customer-support-ai-agent-n8n.json
└── workflow-overview.webp
```

## 📥 Setup & Installation

### 1. Download the Workflow

Download `customer-support-ai-agent-n8n.json` from this repository.

### 2. Import into n8n

1. Open your n8n instance.
2. Select the workflow import option.
3. Choose **Import from File**.
4. Upload the downloaded JSON file.

### 3. Configure Groq Credentials

1. Open the **Groq Chat Model** node.
2. Add your own Groq API credentials inside n8n.
3. Configure the chat model.

### 4. Configure API Tools

1. Open the three HTTP Request Tool nodes.
2. Configure the required authentication credentials.
3. Review the API endpoint URLs and request parameters.
4. Make sure the API endpoints are accessible.

### 5. Test the Workflow

1. Replace required placeholder values, such as `YOUR_ASSESSMENT_ID`, with valid values if required by the API.
2. Test each API tool individually.
3. Open the chat interface.
4. Send sample customer queries.
5. Verify that the AI Agent selects the correct tools and generates appropriate responses.

## 🔐 Security & Privacy

- Never upload API keys, passwords, or authentication tokens to GitHub.
- Configure credentials securely inside n8n.
- Avoid exposing private webhook URLs or session information.
- Use dummy customer and order information for testing.
- Replace placeholder values with your own valid configuration where required.
- Review API endpoints and authentication settings before executing the workflow.

## 🎯 Learning Outcomes

Through this project, I explored:

- Building AI Agent workflows using n8n.
- Integrating Groq LLM with an AI Agent.
- Connecting multiple API tools to an AI Agent.
- Working with HTTP Request Tool integrations.
- Automating customer support operations.
- Processing customer queries using AI.
- Designing multi-tool AI automation workflows.

## 🔮 Future Improvements

- Add conversation memory.
- Integrate a database for customer information.
- Improve error handling and API response validation.
- Implement human-agent escalation.
- Add more customer support tools.
- Improve response accuracy and monitoring.

## 👨‍💻 Author

**Aditya Kumar Sharma**

- GitHub: [@Adityakrsharma7910](https://github.com/Adityakrsharma7910)
- Projects: [Explore My GitHub Repositories](https://github.com/Adityakrsharma7910?tab=repositories)

## 📌 Disclaimer

This project is developed for learning and portfolio purposes. The API endpoints used in this workflow are associated with a learning environment and may require valid course access or assessment credentials.

This project is not affiliated with or officially endorsed by n8n or Groq.

---

⭐ If you find this project useful, consider giving this repository a star!
