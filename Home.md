## CloudSteps - Architecture (Short brief)

## Information systems / application architecture > System Context Diagram

```mermaid
flowchart TB
  learner["<b>Learner</b><br/>[Person]<br/>Prepares a cloud certification,<br/>on a smartphone, a tablet or a laptop"]:::person
  admin["<b>Administrator</b><br/>[Person]<br/>Owns and operates the application,<br/>authors and reviews the questions"]:::person
  cloudsteps["<b>CloudSteps</b><br/>[Software System]<br/>Quizzes per certification chapter,<br/>results day by day, ChatBot explaining<br/>the cloud services of a question"]:::system
  llm["<b>Azure AI Foundry</b><br/>[External System]<br/>Language model (LLM) gpt-5.4-mini"]:::external
  github["<b>GitHub</b><br/>[External System]<br/>Repository and CI/CD pipeline<br/>(GitHub Actions)"]:::external
  monitor["<b>Azure Monitor and Cost Management</b><br/>[External System]<br/>Budget, quota alerts, logs"]:::external
  learner -->|"Answers quizzes, asks the ChatBot<br/>[HTTPS]"| cloudsteps
  admin -->|"Manages the accounts and the guest mode<br/>[admin utilities, SQL over TLS]"| cloudsteps
  admin -->|"Pushes code and questions<br/>[Git]"| github
  github -->|"Tests, builds, deploys<br/>[OIDC, Azure APIs]"| cloudsteps
  cloudsteps -->|"Asks for explanations<br/>[HTTPS]"| llm
  monitor -->|"Sends alerts<br/>[email]"| admin
  classDef person fill:#08427B,stroke:#052E56,color:#fff
  classDef system fill:#1168BD,stroke:#0B4884,color:#fff
  classDef container fill:#438DD5,stroke:#2E6295,color:#fff
  classDef component fill:#85BBF0,stroke:#5D82A8,color:#000
  classDef external fill:#999999,stroke:#6B6B6B,color:#fff
```

## Technology architecture > Request flow diagram

Request flow diagram, numbered as in the Azure Architecture Center: each number is a flow of the table below.*

```mermaid
flowchart TB
  Browser["Browser<br/>shell and micro front-ends"]
  Shell["Container App shell<br/>Nginx, single origin"]
  APIM["Azure API Management<br/>Consumption, quotas"]
  Auth["Container App auth<br/>auth API, LoginBlock"]
  Game["Container App game<br/>game API, QuizBlock, question files"]
  Chatbot["Container App chatbot<br/>chatbot API, ChatBotBlock"]
  AuthDB[("Azure SQL Database<br/>auth-db")]
  GameDB[("Azure SQL Database<br/>game-db")]
  AI["Azure AI Foundry<br/>gpt-5.4-mini"]

  Browser -->|"1 GET /, /mfe/*, /api/*"| Shell
  Shell -->|"4 GET /mfe/*<br/>remoteEntry.js and static files"| Auth & Game & Chatbot
  Shell -->|"2 /api/* + subscription key"| APIM

  APIM -->|"3 POST /api/auth/login, /guest,<br/>/refresh, /logout"| Auth
  Auth -->|"7 Read the account,<br/>write the session"| AuthDB

  APIM -->|"3 GET /api/game/catalog, /quiz/training/chapter,<br/>POST .../answers"| Game
  Game -->|"7 Read and write the quiz sets,<br/>answers and last chapter"| GameDB

  APIM -->|"3 POST /api/chatbot/messages"| Chatbot
  Chatbot -->|"5 GET /internal/game/questions/Id"| Game
  Chatbot -->|"6 Chat completion"| AI
```
