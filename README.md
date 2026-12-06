# 🏭 AI Manufacturing Intelligence

An AI-powered Manufacturing Intelligence Dashboard designed to monitor machine performance, track operational status, and provide intelligent insights for manufacturing environments.

## 📌 Project Overview

AI Manufacturing Intelligence is a web-based application developed to simplify manufacturing operations monitoring. It provides a centralized dashboard to track machine status, monitor maintenance information, and visualize important manufacturing data.

The system helps users understand machine performance and make better operational decisions through a simple and user-friendly interface.

## ✨ Key Features

- 📊 **Dashboard Monitoring** – View important manufacturing statistics.
- ⚙️ **Machine Management** – Monitor machine details and operational status.
- 🟢 **Running Status** – Track currently running machines.
- 🔧 **Maintenance Tracking** – Identify machines that require maintenance.
- 🤖 **AI-Based Insights** – Display AI-related analysis and accuracy information.
- 🔐 **User Authentication** – Login functionality for application access.
- 📁 **Excel Export** – Export manufacturing data into Excel reports.

## 🛠️ Technologies Used

| Category | Technology |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML, CSS, JavaScript |
| Database | MySQL |
| Database Server | XAMPP |
| Data Export | Excel |
| AI | AI-based analysis |

## 📊 Dashboard Highlights

The dashboard displays manufacturing information such as:

- Total Machines: 4
- Running Machines: 2
- Maintenance Machines: 2
- AI Accuracy: 92.6%

*These are sample project dashboard values and may vary based on the database records.*

## 📂 Project Structure

```text
AI-Manufacturing-Intelligence/
│
├── app.py
├── templates/
│   ├── login.html
│   └── dashboard.html
│
├── static/
│   ├── css/
│   │   ├── login.css
│   │   └── style.css
│   └── js/
│
├── requirements.txt
└── README.md
```

*Adjust the structure to match the actual files in your repository.*

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/logeshwaris19/AI-Manufacturing-Intelligence.git
```

### 2. Navigate to the Project Folder

```bash
cd AI-Manufacturing-Intelligence
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure the Database

- Start Apache and MySQL using XAMPP.
- Create the required MySQL database.
- Configure the database connection settings in the project.

### 7. Run the Application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

## 🎯 Project Objective

To develop a smart manufacturing monitoring platform that helps users track machine operations, identify maintenance requirements, and access manufacturing insights through a centralized dashboard.

## 👩‍💻 Developer

**Logeshwari S**  
B.Tech – Information Technology

GitHub: [logeshwaris19](https://github.com/logeshwaris19)

## 📌 Future Enhancements

- Real-time machine monitoring
- Predictive maintenance
- Advanced AI-based failure detection
- Interactive analytics and reports

---

⭐ If you find this project interesting, consider giving it a star!
