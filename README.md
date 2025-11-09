# ArcPay Agentic Financial System

ArcPay is a prototype of an agentic financial system that understands and executes user commands for payments and stock transactions. It leverages a multi-agent architecture to process natural language, assess risk, and execute financial tasks in a secure and controlled manner.

## Execution Workflow

The system follows a structured workflow to process user requests:

1.  **Intent Recognition (`IntentAgent`)**: The user's command (text or audio) is first processed by the `IntentAgent`. This agent's primary role is to understand the user's intent (e.g., make a payment, buy a stock, query transaction history) and extract key entities like amount, currency, recipient, and scheduling details. It then routes the request to the appropriate specialized agent.

2.  **Specialized Agent Processing**:
    *   **`StockAgent`**: If the intent is to purchase a stock, the `StockAgent` takes over. It identifies potential stocks based on the user's criteria (e.g., sector, value), presents recommendations, and, once a selection is made, prepares a formal payment payload.
    *   **`QueryAgent`**: For queries about transaction history, upcoming payments, or account balances, the `QueryAgent` gathers the relevant information from the data stores and provides a natural language response.

3.  **Risk Assessment (`GuardianAgent`)**: All financial transactions are funneled to the `GuardianAgent`. This agent acts as a security layer, performing a comprehensive risk assessment. It considers factors like the transaction amount, recipient whitelist status, user's balance, and other behavioral features. Based on its analysis, it can:
    *   **Approve**: If the risk is low, it approves the transaction and schedules it for execution.
    *   **Deny**: If the risk is too high, it denies the transaction.
    *   **Flag for Review**: For borderline cases, it can flag the transaction for manual review.
    *   **Request Confirmation**: It can ask the user for explicit confirmation before proceeding.

4.  **Transaction Execution (`ExecutionEngine` & `PaymentScheduler`)**: Approved transactions are picked up by the `PaymentScheduler`. At the scheduled time, the scheduler invokes the `ExecutionEngine`, which communicates with external APIs (e.g., Circle for payments) to execute the transaction.

5.  **Monitoring and Notifications**:
    *   **`BalanceMonitor`**: Continuously checks the user's balance to ensure funds are sufficient for scheduled payments.
    *   **`NotificationService`**: Keeps the user informed about transaction statuses, balance alerts, and other important events via email, SMS, or push notifications.
    *   **`SyncValidator`**: Periodically runs checks to ensure data consistency between the risk assessments and the payment records.

## Stock Purchase Logic (USDC Margin Trading)

A unique feature of this system is its conceptual approach to stock trading using USDC. Since stocks cannot be purchased directly with USDC, ArcPay proposes a novel mechanism:

1.  **Partnership with a Brokerage**: We envision partnering with a licensed brokerage firm that supports cryptocurrency deposits.

2.  **USDC as Margin**: When a user commands the system to buy a stock:
    *   The system transfers the specified amount of USDC from the user's wallet to the brokerage partner's wallet.
    *   This USDC is held as collateral, providing the necessary margin for the trade.

3.  **Executing the Trade**:
    *   **For a "Buy" (Long Position)**: The broker uses the margin to purchase the desired stock on the open market.
    *   **For a "Sell" (Short Position)**: The broker can use the USDC collateral to facilitate a short sale, borrowing the stock and selling it with the expectation of buying it back at a lower price.

4.  **Settlement**: When the user decides to close their position, the broker sells the stock. The resulting funds, after deducting any fees or losses, are converted back to USDC and returned to the user's ArcPay wallet. This model allows for seamless stock trading within a crypto-native environment.

## Getting Started

To run this project, you'll need to configure your environment.

1.  **Clone the repository**:
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```

2.  **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

3.  **Configure the System**:
    Update the `system_config.json` file with your specific settings. The following are placeholder examples; please replace them with your actual data.

    ```json
    {
      "circle": {
        "apiBaseUrl": "https://api-sandbox.circle.com",
        "apiKey": "env:CIRCLE_API_KEY"
      },
      "models": {
        "shared": {
          "name": "Qwen/Qwen3-0.6B"
        }
      },
      "notification": {
        "emailProvider": "sendgrid",
        "smsProvider": "twilio",
        "adminEmail": "you@example.com"
      },
      "dataPaths": {
        "userDatabase": "user_database.json",
        "paymentSchedule": "payment_schedule.json",
        "riskAssessmentDb": "risk_assessment_db.json",
        "stockMarketDb": "stock_market_db.json"
      },
      "demo": {
        "userId": "demo-user-123",
        "recipientId": "demo-recipient-456",
        "defaultAmount": 50.0
      }
    }
    ```

    You will also need to populate the `.json` database files (`user_database.json`, `stock_market_db.json`, etc.) with initial data relevant to your use case.

4.  **Run the application**:
    ```bash
    uvicorn rest_api:app --reload
    ```