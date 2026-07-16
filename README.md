# CollaborateAI
CollaborateAI is an AI-powered web application that simplifies academic project and hackathon team formation using hybrid recommendations. It matches students based on skills, interests, and goals to build balanced teams, improving collaboration through intelligent, data-driven matchmaking.


🤝 CollaborateAI – Smart Team Matching Platform

CollaborateAI is an AI-powered full-stack web application designed to simplify academic project and hackathon team formation. Instead of manually searching for teammates, the platform intelligently recommends compatible students based on technical skills, project interests, preferred roles, learning goals, and complementary expertise. The goal is to create balanced, diverse, and high-performing teams that foster collaboration and improve project success.

---

🚀 Features

- 🔐 Secure student authentication
- 👤 Personalized student profiles
- 🧠 AI-powered hybrid team recommendation system
- 🎯 Skill-based compatibility matching
- 📩 Team invitations and acceptance workflow
- 👥 Team management dashboard
- 📊 Team strength analysis and analytics
- 📈 Dashboard with progress tracking and statistics
- 📱 Responsive, modern, and mobile-friendly UI

---

🛠 Tech Stack

Frontend

- HTML5
- CSS3
- Bootstrap 5
- JavaScript
- Bootstrap Icons
- Chart.js

Backend

- Python
- Flask

Database

- SQLite
- SQLAlchemy ORM

Authentication

- Flask Sessions
- Secure password hashing

---

🎯 Compatibility Scoring Algorithm

CollaborateAI recommends teammates using a hybrid scoring system.

Criteria| Score
Same Project Domain| +40
Complementary Technical Skills| +30
Matching Learning Goals| +15
Different Preferred Roles| +10
Same Experience Level| +5

Students are ranked based on their total compatibility score, ensuring balanced and effective teams.

---

👤 Student Profile

Students can customize their profiles by adding:

- Personal Information
- Department & Year
- Technical Skills
- Preferred Role
- Project Domain
- Learning Goals
- Experience Level
- Availability

---

👥 Team Formation

Students can:

- Discover recommended teammates
- Send and receive invitations
- Form project teams
- View assigned roles
- Analyze team strengths
- Identify missing technical skills

The platform also generates a Team Strength Report to help build well-balanced teams.

---

📊 Dashboard Analytics

The dashboard provides insights such as:

- Total Students
- Active Teams
- Invitations Sent
- Invitations Accepted
- Profile Completion Percentage
- Team Strength Meter

Interactive charts and progress indicators help users monitor collaboration effectively.

---

🗄 Database Schema

Students

- id
- name
- email
- password
- department
- year
- skills
- preferred_role
- project_domain
- learning_goal
- experience
- availability

Invitations

- id
- sender_id
- receiver_id
- status

Teams

- id
- team_name

Team Members

- team_id
- student_id

---

🎨 User Interface

CollaborateAI features a clean and modern interface with:

- Blue & White theme
- Responsive layout
- Sidebar navigation
- Dashboard cards
- Rounded buttons
- Gradient headers
- Progress bars
- Smooth animations
- Mobile-friendly design

---

📂 Project Structure

CollaborateAI/
│── app.py
│── models.py
│── requirements.txt
│── static/
│   ├── css/
│   ├── js/
│   └── images/
│── templates/
│   ├── login.html
│   ├── dashboard.html
│   ├── profile.html
│   ├── team_finder.html
│   ├── my_team.html
│   └── settings.html
│── database.db
│── README.md

---

⚙ Installation

git clone https://github.com/your-username/CollaborateAI.git

cd CollaborateAI

python -m venv venv

source venv/bin/activate
# Windows:
venv\Scripts\activate

pip install -r requirements.txt

python app.py

Open your browser and visit:

http://127.0.0.1:5000

---

🔮 Future Scope

- 🤖 AI-based personality matching
- 📄 Resume analysis
- 🐙 GitHub profile integration
- 💼 LinkedIn integration
- 💬 Real-time team chat
- 📅 Availability calendar
- ✅ Skill verification badges
- 📌 Project recommendation system
- 🏆 Hackathon discovery platform

---

👨‍💻 Authors

Developed as an academic project to demonstrate how AI-powered recommendation systems can improve team formation for engineering students, hackathons, and collaborative learning.

---

📜 License

This project is intended for educational and research purposes. Feel free to fork, enhance, and contribute.
