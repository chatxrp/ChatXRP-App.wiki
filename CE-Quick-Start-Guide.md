# Setting Up ChatXRP and Configuring API Keys

This guide walks you through downloading, setting up, and running the ChatXRP application, as well as obtaining and configuring the necessary API keys.

---

## 1. Clone the Repository

First, clone the ChatXRP repository from GitHub:

```bash
git clone https://github.com/chatxrp/ChatXRP.git
cd ChatXRP
```

---

## 2. Create a Virtual Environment

It's recommended to use a virtual environment to manage dependencies. Create and activate one using the following commands:

**For Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**For macOS and Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3. Install Dependencies

Navigate to the `app` directory and install the required packages listed in the `requirements.txt` file:

```bash
cd app
pip install -r requirements.txt
```

---

## 4. Obtain API Keys

You will need API keys for OpenAI, XUMM, Pinecone, and Langsmith (for debugging). Follow the instructions below to obtain them.

### OpenAI API Key
- **Visit the OpenAI Platform:**  
  Go to the [OpenAI API Keys page](https://platform.openai.com/account/api-keys) and log in.
- **Generate a New API Key:**  
  If you do not already have one, click on “Create new secret key.” Save the generated key securely.

### XUMM Developer/App Keys
- **Access the XUMM Developer Portal:**  
  Visit the [XUMM Developer documentation](https://xumm.readme.io/) and sign in or register.
- **Create an Application:**  
  In your developer dashboard, create a new application. This will provide you with the **XUMM_API_KEY** and **XUMM_API_SECRET**. Keep these values confidential.

### Pinecone Vectors API Key
- **Sign Up or Log In:**  
  Head to the [Pinecone Console](https://app.pinecone.io/) and sign in or create an account.
- **Create an API Key:**  
  In your account settings or project dashboard, locate the API keys section and generate a new API key for your vector database usage.

### Langsmith API Key (For Debugging)
- **Refer to Langsmith Documentation:**  
  If you need Langsmith API access for debugging purposes, check the official Langsmith documentation or portal. Follow the instructions provided to create an account and generate an API key.

> **Note:** The process for obtaining the Langsmith API key may vary depending on the version or your project requirements. Consult the Langsmith documentation for precise steps.

---

## 5. Configure API Keys in `secrets.toml`

After obtaining your API keys, create (or update) a file named **secrets.toml** in your Streamlit project’s `.streamlit` directory. This file will store your API keys securely and make them available in your app via `st.secrets`.

### File Structure

```
ChatXRP/
└── app/
    └── .streamlit/
        └── secrets.toml
```

### Example `secrets.toml` File

```toml
# .streamlit/secrets.toml

# OpenAI API Key
OPENAI_API_KEY = "your_openai_api_key_here"

# XUMM API Keys
XUMM_API_KEY = "your_xumm_api_key_here"
XUMM_API_SECRET = "your_xumm_api_secret_here"

# Pinecone API Key
PINECONE_API_KEY = "your_pinecone_api_key_here"

# Langsmith API Key (for debugging)
LANGSMITH_API_KEY = "your_langsmith_api_key_here"
LANGSMITH_PROJECT = "your_langsmith_project_name_here"
```

Replace the placeholder text with your actual API keys.

---

## 6. Run the Application

With everything set up, you can now run the ChatXRP application using Streamlit:

```bash
streamlit run main.py
```

This command should be executed from within the `app` directory. The application will start, and you can interact with it through your web browser.

---

By following these steps, you'll have ChatXRP up and running with all necessary API keys configured.
