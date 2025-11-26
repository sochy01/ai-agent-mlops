AI Content Moderation Workflow (Beginner-Friendly Explanation)

This project is a simple and practical demonstration of how an AI Agent, n8n workflow automation, Docker, and a PostgreSQL database can work together to automatically moderate user-generated content.

It is designed so that even someone with no background in AI or DevOps can read it and understand what is happening.

 What This Project Does 

Imagine you are running a forum where people post messages all the time.

Instead of checking every message yourself, this project gives you an AI assistant that:

Receives incoming posts

Sends each post to an AI model to check if it is:

👍 Acceptable

⚠️ Needs human review

🚫 Toxic or spam

Sorts each post into the correct category

Saves the results into a PostgreSQL database

Logs every action the AI takes for transparency

Everything happens automatically inside an n8n workflow, and all services run together using Docker Compose.

🧱 Technologies Used
Tool	Purpose
Docker / Docker Compose	Runs all services easily in containers
n8n	Automates the workflow and connects everything
Python FastAPI model_service	Classifies posts using AI
PostgreSQL	Stores accepted posts, flagged posts, spam, and logs
📂 Project Structure
ai-agent-mlops/
│
├── docker-compose.yml
│
├── model_service/
│   ├── main.py            # FastAPI backend for AI classification
│   └── requirements.txt
│
└── docs/
    ├── architecture.png   # Architecture diagram (your screenshot)
    ├── workflow_diagram.png   # Screenshot of n8n workflow
    └── demo_steps.md      # Step-by-step explanation

⚙️ How It Works (Workflow Overview)

Webhook Node
Receives a batch of example posts from your browser.

Split Out Items Node
Breaks the batch into one post at a time.

HTTP Request Node
Sends each post to your AI model:

POST /classify
{
  "text": "user message here"
}


Switch Node
Looks at the AI’s response and decides the correct branch:

acceptable

needs_review

toxic

spam

PostgreSQL Nodes
Each branch insert the post into the correct database table:

accepted_content

flagged_content

spam_content

Audit Log Node
Records:

the post text

the category

the action taken

🗄️ Database Tables

You created your own tables manually inside PostgreSQL:

CREATE TABLE accepted_content (
  id SERIAL PRIMARY KEY,
  text TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE flagged_content (
  id SERIAL PRIMARY KEY,
  text TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE spam_content (
  id SERIAL PRIMARY KEY,
  text TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE audit_logs (
  id SERIAL PRIMARY KEY,
  post_id TEXT,
  category TEXT,
  action TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

🚀 How to Run Everything
1. Start the project

In your project folder:

docker-compose up --build


This launches:

n8n

model_service (AI)

PostgreSQL

2. Open n8n

Visit:

http://localhost:5678


Log in using your Basic Auth credentials.

3. Import your workflow

Click the three dots

Select Import From File

Choose: ai_agent_workflow.json

4. Click “Execute Workflow”

After running the workflow:

Posts are classified

Results are inserted into PostgreSQL

Audit logs are created

5. Check your database (optional)
docker exec -it ai-agent-mlops-postgres-1 psql -U n8n -d n8n


Then:

SELECT * FROM accepted_content;
SELECT * FROM flagged_content;
SELECT * FROM spam_content;
SELECT * FROM audit_logs;
