# AI-powered Resume Analyzer & Job Matcher

An intelligent web application that helps job seekers optimize their resumes and discover jobs that best fit their profiles. Built with **Next.js**, **Express.js**, **MongoDB**, and **Google OAuth** authentication, it leverages AI to analyze resumes, score ATS compatibility, and match resumes to job descriptions.

---

## 🚀 Features

- **Google Login Authentication**  
  Secure and easy sign-in using Google OAuth.

- **Resume Upload & PDF Parsing**  
  Upload your resume (PDF), which is parsed for analysis.

- **AI-powered Resume Analysis**  
  - ATS (Applicant Tracking System) score
  - Skill gap identification
  - Constructive, actionable feedback

- **Job Description Matching**  
  Compare your resume with job descriptions and get a compatibility score.

- **Dashboard & History**  
  Access a dashboard with your upload and analysis history.

- **Visualizations**  
  Interactive charts and graphs for feedback and scoring.

---

## 🏗️ Tech Stack

- **Frontend:** [Next.js](https://nextjs.org/)
- **Backend:** [Express.js](https://expressjs.com/)
- **Database:** [MongoDB](https://www.mongodb.com/)
- **Authentication:** [Google OAuth](https://developers.google.com/identity/protocols/oauth2)
- **AI/NLP:** Integration with language models (OpenAI, Hugging Face, etc.)
- **Visualization:** Chart.js, Recharts, or similar libraries

---

## 📐 Architecture Overview

- **Modular full-stack app:**  
  - Next.js frontend communicates with Express.js backend via REST APIs.
  - MongoDB stores user data, resumes, and analysis reports.
  - Google OAuth secures user authentication.
  - AI/NLP models provide resume analysis and job matching.

---

## 🛠️ Setup & Installation

### Prerequisites

- Node.js & npm/yarn
- MongoDB Atlas or local instance
- Google Cloud OAuth credentials
- API keys for AI/NLP services (optional for advanced analysis)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/Dark2711/resume-analyzer.git
   cd resume-analyzer
   ```

2. **Install dependencies**
   ```bash
   # For frontend
   cd client
   npm install
   or
   pnpm install

   # For backend
   cd ../server
   npm install
   or
   pnpm install
   ```

3. **Configure environment variables**

   Create `.env` files in both `frontend` and `backend` directories:
   - MongoDB connection URI
   - Google OAuth credentials
   - AI/NLP API keys

4. **Run the application**
   ```bash
   # Backend
   cd server
   npm run dev
   or 
   pnpm dev

   # Frontend
   cd ../frontend
   npm run dev
   or
   pnpm dev
   ```

5. **Access the app**
   - Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 🎯 Usage

1. **Sign in** with Google.
2. **Upload your resume** (PDF format).
3. **Receive AI-powered feedback** and ATS score.
4. **Paste job descriptions** to compare compatibility.
5. **Track history** and view analysis reports from your dashboard.

---

## 📊 Screenshots

<!-- Add screenshots of dashboard, resume analysis, job match chart, etc. -->

---

## 🌟 Why This Project?

- **Real-world impact:**  
  Empowers job seekers with tools to optimize applications and increase interview chances.

- **Portfolio strength:**  
  Demonstrates full-stack and AI integration skills, modern UI design, and problem-solving for hiring challenges.

- **Scalable & extensible:**  
  Add new features, integrate with job boards, or expand AI capabilities easily.

---

## 📝 Contributing

Pull requests and suggestions are welcome!  
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## 📄 License

[MIT License](LICENSE)

---

## 💬 Contact

Questions or feedback?  
Open an issue or reach out via [GitHub Discussions](https://github.com/Dark2711/your-repo-name/discussions).
