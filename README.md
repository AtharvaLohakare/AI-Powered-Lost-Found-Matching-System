# 🔍 AI-Powered Lost & Found Matching System

An intelligent Lost and Found platform designed to help people report missing belongings and discover potentially matching found items.

The project combines a web-based reporting system with Python-based text and image similarity techniques to support lost-and-found item matching.

## ✨ Features

- 🔐 User authentication and account management
- 📝 Report lost and found items
- 🖼️ Upload item images
- 📋 Browse and manage item reports
- 🔎 Text similarity matching
- 🎨 Image similarity comparison
- 💬 User messaging and communication
- 🔔 Notifications and verification requests
- 👥 Community features
- 📱 Responsive web interface

## 🤖 Matching Approach

The project includes two Python-based matching modules:

**Text Similarity**
- Tokenizes item descriptions.
- Compares shared words.
- Calculates a similarity score.

**Image Similarity**
- Perceptual Hash (pHash)
- Difference Hash (dHash)
- Average Hash (aHash)
- RGB color histogram comparison

The image similarity score combines these techniques using weighted values:

| Technique | Weight |
|---|---:|
| pHash | 40% |
| dHash | 25% |
| aHash | 15% |
| Color similarity | 20% |

## 🛠️ Tech Stack

**Frontend**
- HTML5
- CSS3
- JavaScript

**Backend**
- Python
- FastAPI
- SQLAlchemy

**Image Processing**
- Pillow
- ImageHash
- NumPy

**Database & Services**
- MySQL
- Cloudinary
- Python dotenv

## 📁 Project Structure

```text
AI-Powered-Lost-Found-Matching-System/
│
├── backend/
│   ├── main.py
│   ├── database.py
│   ├── models.py
│   ├── image_matcher.py
│   ├── text_matcher.py
│   └── test files
│
├── index.html
├── login.html
├── signup.html
├── community.html
├── items.html
├── item-detail.html
├── report-lost.html
├── report-found.html
├── my-reports.html
├── messages.html
├── notifications.html
├── verification-requests.html
│
├── auth.js
├── script.js
├── items.js
├── item-detail.js
├── messages.js
├── notifications.js
├── style.css
├── auth.css
├── notifications.css
├── config.js
├── requirements.txt
└── README.md
```

## ⚙️ Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/AtharvaLohakare/AI-Powered-Lost-Found-Matching-System.git
```

### 2. Install dependencies

```bash
cd AI-Powered-Lost-Found-Matching-System
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file and configure the required database and service credentials.

```env
DATABASE_URL=your_database_connection
```

Configure any additional credentials required by your application.

### 4. Run the backend

```bash
uvicorn backend.main:app --reload
```

### 5. Open the frontend

Open `index.html` using a local development server.

## 🎯 Project Goal

To make the process of finding lost belongings easier by combining digital reporting, image comparison, and text similarity techniques in one platform.

## 👨‍💻 Developer

**Atharva Lohakare**

GitHub: [@AtharvaLohakare](https://github.com/AtharvaLohakare)

Portfolio: [atharvalohakare.netlify.app](https://atharvalohakare.netlify.app/)

---

⭐ If you find this project interesting, consider giving it a star!
