📌 FastAPI + PostgreSQL Project

A backend API built with FastAPI and PostgreSQL that includes user authentication, profile management, and support for storing & displaying profile photos directly in Swagger UI.

🚀 Features

🔐 User authentication (JWT-based or session-based)

👤 Profile management (create, update, delete users)

🖼️ Profile photo support:

Upload and store profile photos in PostgreSQL (BYTEA)

Fetch and render photos via /profile/photo/{user_id}

Auto-embedded image preview in Swagger UI

📄 RESTful API endpoints with OpenAPI documentation

🛢️ PostgreSQL + SQLAlchemy/SQLModel ORM

✅ Input validation with Pydantic

⚡ Fast, async-ready backend

📂 Project Structure
fastapi-postgres-project/
│── app/
│   ├── main.py              # Entry point  
│   ├── database.py          # DB connection setup  
│   ├── models.py            # SQLAlchemy/SQLModel models  
│   ├── schemas.py           # Pydantic schemas  
│   ├── routes/
│   │   └── profile.py       # Profile routes (photo upload/view)  
│   ├── utils.py             # Helper functions  
│── requirements.txt         # Dependencies  
│── README.md                # Project documentation  

🛠️ Installation & Setup
1️⃣ Clone the repository
git clone https://github.com/yourusername/fastapi-postgres-project.git
cd fastapi-postgres-project

2️⃣ Create and activate a virtual environment
python -m venv venv
source venv/bin/activate   # Linux / Mac
venv\Scripts\activate      # Windows

3️⃣ Install dependencies
pip install -r requirements.txt

4️⃣ Configure PostgreSQL

Create a database (e.g., fastapi_db)

Update DATABASE_URL in app/database.py with your credentials:

DATABASE_URL = "postgresql+psycopg2://username:password@localhost:5432/fastapi_db"

5️⃣ Run migrations (if using Alembic)
alembic upgrade head

6️⃣ Start the FastAPI server
uvicorn app.main:app --reload


Server runs at 👉 http://127.0.0.1:8000

📖 API Docs

Swagger UI → http://127.0.0.1:8000/docs

ReDoc → http://127.0.0.1:8000/redoc

✅ Profile photos will appear as embedded images inside Swagger!

📷 Example API Usage
Upload Profile Photo
POST /profile/photo/{user_id}
Content-Type: multipart/form-data


Body:

file: image file (PNG/JPEG)

Get Profile Photo
GET /profile/photo/{user_id}


Response: Image preview in Swagger / Browser

🔮 Next Steps / Suggested Features

Password reset & email verification

Role-based access control (Admin, User)

Activity logs & audit trails

Image compression & size validation

Cloud storage integration (AWS S3, GCP, or Azure)

📜 License

MIT License © 2025
