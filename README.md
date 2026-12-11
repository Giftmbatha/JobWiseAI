# JobWiseAI

AI-Powered Job Portal, a modern **job portal web application** built with **React (Vite)** for the frontend and **FastAPI** for the backend.

---

## Tech Stack
**Backend**
- [FastAPI](https://fastapi.tiangolo.com/)
- SQLAlchemy (ORM)
- SQLite (default, can be swapped with PostgreSQL/MySQL)
- JWT authentication (`python-jose`)
- Password hashing with Passlib

**Frontend**
- React (with Vite or CRA, depending on setup)
- Fetch API / Axios for backend communication
- TailwindCSS (if enabled for styling)

---

### Backend Setup

```bash
python -m venv venv
source venv/bin/activate   # On Mac/Linux
venv\Scripts\activate      # On Windows
```

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Run backend server

```bash
uvicorn app.main:app --reload
```

Backend will run on:
[http://127.0.0.1:8000](http://127.0.0.1:8000)

---

## Frontend Setup

### 1. Navigate to frontend folder

```bash
cd frontend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start development server

```bash
npm run dev
```

Frontend will run on:
[http://localhost:5173](http://localhost:5173) (if using Vite)
[http://localhost:3000](http://localhost:3000) (if CRA)


## Screenshots
>> User login page
<img width="1919" height="926" alt="Screenshot 2025-10-08 222501" src="https://github.com/user-attachments/assets/b657b269-6ebd-45ca-9116-95b3f9a6d9f7" />

>>User Signup page

<img width="1919" height="930" alt="Screenshot 2025-10-08 222247" src="https://github.com/user-attachments/assets/3ecf2917-d82f-4c36-a9b4-f95ce44bb17b" />

>> Employer dashboard, employer create a new job posting

<img width="1587" height="916" alt="Screenshot 2025-10-08 224408" src="https://github.com/user-attachments/assets/a6978285-f07c-4dd2-b9fe-8121e99c5598" />


<img width="1838" height="900" alt="Screenshot 2025-09-05 225333" src="https://github.com/user-attachments/assets/d79042d2-2c43-4cc8-b7c4-c5de24dbdd6e" />

>> Job Seek dashboard, uploads CV also sees available job posts

<img width="1919" height="923" alt="Screenshot 2025-10-08 223119" src="https://github.com/user-attachments/assets/56982b57-a5bd-41b0-a6c1-c5b5da2bcde4" />

>> AI recommended job along with the match percentage from the uploaded CV

<img width="1835" height="929" alt="Screenshot 2025-09-05 225040" src="https://github.com/user-attachments/assets/702ba0d7-5bb3-4461-b2c4-f069fe58fee2" />

>> Quick Application modal

<img width="1916" height="912" alt="Screenshot 2025-10-08 223340" src="https://github.com/user-attachments/assets/3a6fe365-af53-4e73-9410-9b37b2915e17" />

>> Employer can see recommended candidates for the job they posted along with the match percentage

<img width="1436" height="815" alt="Screenshot 2025-10-08 224531" src="https://github.com/user-attachments/assets/d7e55ec6-c55b-4c3c-a242-e827d75f7bdd" />

>> Admin Dashboard for analytics

<img width="1644" height="915" alt="Screenshot 2025-10-08 225954" src="https://github.com/user-attachments/assets/e07f0501-b6a9-4cd1-b5d0-3555d57b40d0" />

<img width="1537" height="922" alt="Screenshot 2025-10-08 231306" src="https://github.com/user-attachments/assets/20934144-dcca-40d7-8749-26d6fedd9ad4" />

---
