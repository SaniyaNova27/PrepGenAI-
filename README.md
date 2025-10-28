
# 🤖 PrepGenAI – AI-Based Mock Interview Taker

**PrepGenAI** is a full-stack **MERN application** that simulates **technical mock interviews** using **Google Gemini 1.5 Flash**.  
It enables users to practice real-time, domain-specific interview questions, receive **AI-generated feedback**, and track their performance insights — all in one intuitive platform.

---

## 🌟 Key Features

- 🧠 **AI-Powered Question Generation:** Dynamically generates technical questions tailored to each user’s selected domain (e.g., Web Development, Data Structures, or DBMS).  
- ✍️ **Interactive Answer Submission:** Users can respond to questions in real-time through a clean, responsive interface.  
- ✅ **AI Feedback Generator:** Gemini analyzes answers and delivers **personalized, constructive feedback** on content accuracy, clarity, and confidence.  
- 📊 **Performance Dashboard:** Visualizes interview insights with detailed performance metrics and progress over time.  
- 🔐 **Authentication & Authorization:** JWT-secured login and signup ensure user data privacy.  
- 💾 **Data Storage:** MongoDB stores user profiles, interview sessions, questions, and feedback efficiently.  
- 💬 **Responsive UI:** Optimized for both desktop and mobile experiences.  

---

## 🧩 Tech Stack

| Category | Technologies Used |
|-----------|------------------|
| 🌐 **Frontend** | React.js, React Router, CSS Modules / Bootstrap |
| ⚙️ **Backend** | Node.js, Express.js |
| 🗄️ **Database** | MongoDB Atlas |
| 🤖 **AI Model** | Google Gemini 1.5 Flash (via API) |
| 🔐 **Authentication** | JWT (JSON Web Tokens) |
| 🧰 **Version Control** | Git & GitHub |

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/yourusername/PrepGenAI.git
cd PrepGenAI
````

### 2️⃣ Install Dependencies

**For Frontend:**

```bash
cd frontend
npm install
```

**For Backend:**

```bash
cd backend
npm install
```

### 3️⃣ Configure Environment Variables

Create a `.env` file inside the **backend/** directory and add:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
```

### 4️⃣ Run the Application

**Start Backend:**

```bash
npm run dev
```

**Start Frontend:**

```bash
cd frontend
npm run dev
```

---

## 📸 UI Highlights

| Feature                      | Description                                                               |
| ---------------------------- | ------------------------------------------------------------------------- |
| 🎯 **Interview Screen**      | Real-time AI-generated questions and answer typing interface.             |
| 💬 **Feedback Panel**        | Gemini-based personalized feedback on every answer.                       |
| 📊 **Performance Dashboard** | Visual progress tracking of past interview scores and performance graphs. |
| 🔑 **Authentication Pages**  | Smooth and secure login/signup UI.                                        |

---

## 🔮 Future Enhancements

* 🎙️ **Voice-Based Interview Mode:** Allow users to speak answers instead of typing — for a more realistic experience.
* 🧑‍🏫 **AI Interview Coach:** Personalized guidance based on recurring weaknesses.
* 📈 **Advanced Analytics:** Deep dive into topic-wise performance and skill improvement graphs.
* 🌍 **Multi-Domain Support:** Include HR, aptitude, and behavioral interview modules.
* 🕹️ **Gamified Experience:** Earn badges, streaks, and levels for consistent practice.
* 📹 **Video Mock Interviews:** Integration with webcam support for simulated face-to-face interviews.

---

## 💡 Learnings & Impact

* Strengthened full-stack development skills using **MERN stack architecture**.
* Implemented **real-time AI integration** using Gemini API.
* Enhanced **user experience design** through intuitive UI and smooth feedback loops.
* Built a scalable platform that bridges the gap between AI and skill-based interview preparation.

---

## 👩‍💻 Author

**Saniya Hussain**
Full-Stack Developer | Passionate about building AI-driven, real-world web solutions

🔗 [LinkedIn](https://www.linkedin.com/in/saniya-hussain-4b9090299)
💻 [GitHub](https://github.com/yourgithubusername)

---

⭐ *If you found this project helpful or inspiring, don’t forget to star the repo!* ⭐

```


