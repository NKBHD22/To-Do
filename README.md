# ✅ To-Do List App

A lightweight, Dockerized To-Do List application built with **Python + Flask** and a modern HTML/CSS frontend.  
Data is stored **in-memory** (resets on container restart) — perfect for learning Docker and AWS deployment.

---

## 📁 Project Structure

```
ToDo/
├── app.py              # Flask backend (REST API + page route)
├── requirements.txt    # Python dependencies
├── Dockerfile          # Docker image definition
├── .dockerignore       # Files excluded from Docker build context
├── README.md           # This file
└── templates/
    └── index.html      # Frontend (HTML + CSS + JS)
```

---

## 🚀 Running Locally (without Docker)

```bash
# 1. Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Mac/Linux

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the app
python app.py
```

Open your browser at: **http://localhost:5000**

---

## 🐳 Docker — Build & Run

### Build the image
```bash
docker build -t todo-app .
```

### Run the container
```bash
docker run -d -p 5000:5000 --name todo-app todo-app
```

Open your browser at: **http://localhost:5000**

### Stop & remove the container
```bash
docker stop todo-app
docker rm todo-app
```

---

## ☁️ AWS Deployment Tips

### Push image to Amazon ECR (Elastic Container Registry)
```bash
# Authenticate Docker with ECR
aws ecr get-login-password --region <your-region> | \
  docker login --username AWS --password-stdin <your-account-id>.dkr.ecr.<your-region>.amazonaws.com

# Tag your image
docker tag todo-app:latest <your-account-id>.dkr.ecr.<your-region>.amazonaws.com/todo-app:latest

# Push the image
docker push <your-account-id>.dkr.ecr.<your-region>.amazonaws.com/todo-app:latest
```

### Port Mapping Note
> ⚡ The container listens on **port 5000**.  
> When deploying to AWS (e.g., ECS, App Runner, or an EC2 instance), map **port 80 → 5000** so the app is accessible on the standard web port:
> ```
> Host Port 80  →  Container Port 5000
> ```

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/tasks` | List all tasks |
| `POST` | `/api/tasks` | Add a new task (`{"title": "..."}`) |
| `DELETE` | `/api/tasks/<id>` | Delete a task |
| `PATCH` | `/api/tasks/<id>/toggle` | Toggle task done/undone |

---

## 🛠️ Tech Stack

- **Backend:** Python 3.9, Flask 3
- **Frontend:** Vanilla HTML, CSS, JavaScript
- **Container:** Docker (`python:3.9-slim`)
- **Cloud:** AWS-ready (ECR + ECS / App Runner / EC2)
