# Intelligo.AI 🚀

**Intelligo.AI** is a full-stack **AI-powered SaaS application** built with the **PERN Stack (PostgreSQL, Express, React, Node.js)**.  
It offers a range of intelligent tools that help users generate articles, create blog titles, generate images, remove backgrounds or objects from images, and analyze resumes — all in a clean, responsive web interface.

---

## 🌟 Features

- ✅ **Article Generator**  
  Enter a topic and length → Generate full articles instantly using AI.

- ✅ **Blog Title Generator**  
  Enter keywords and category → Generate creative blog title suggestions.

- ✅ **Image Generator (Premium Feature)**  
  Provide a prompt + style → Generate high-quality images powered by AI.

- ✅ **Background Remover**  
  Upload an image → Remove background automatically and get a transparent image.

- ✅ **Object Remover**  
  Upload an image and specify an object → Remove that object intelligently.

- ✅ **Resume Analyzer**  
  Upload your resume → Get detailed analysis of strengths, weaknesses, and improvement suggestions.

- ✅ User Authentication (Sign-up, Sign-in, Profile Management)  
- ✅ Subscription-based premium features  
- ✅ Real-time interaction with AI APIs

---

## ⚡ Tech Stack

- **Frontend:**  
  React.js + Tailwind CSS – Component-based, responsive UI design.

- **Backend:**  
  Node.js + Express.js – Lightweight API server to handle AI and user requests.

- **Database:**  
  PostgreSQL (Neon) – Serverless relational database for user data and AI-generated content.

- **Authentication & Billing:**  
  Clerk – Secure user authentication + subscription management.

- **Media Management:**  
  Cloudinary – Secure storage and optimized media delivery.

- **AI Integrations:**  
  Clipdrop API – Background & object removal from images.  
  Gemini API (Google AI Studio) – Article generation, blog titles, and resume analysis.

- **Deployment:**  
  Vercel – For frontend and backend hosting.

---

## 🚀 Setup Instructions

### ✅ Server Setup

1. Open project folder in VS Code.
2. Setup Neon for PostgreSQL.  
   👉 [https://neon.com](https://neon.com)

3. Create the database table using SQL Editor:
    ```sql
    CREATE TABLE creations ( 
      id SERIAL PRIMARY KEY, 
      user_id TEXT NOT NULL, 
      prompt TEXT NOT NULL, 
      content TEXT NOT NULL, 
      type TEXT NOT NULL, 
      publish BOOLEAN DEFAULT FALSE, 
      likes TEXT[] DEFAULT '{}', 
      created_at TIMESTAMPTZ DEFAULT NOW(), 
      updated_at TIMESTAMPTZ DEFAULT NOW() 
    );
    ```

4. Setup Cloudinary.  
   👉 [https://cloudinary.com/users/register_free](https://cloudinary.com/users/register_free)

5. Setup Clerk.  
   👉 [https://clerk.com/](https://clerk.com/)

6. Setup Clipdrop API.  
   👉 [https://clipdrop.co/apis](https://clipdrop.co/apis)

7. Setup Gemini API.  
   👉 [https://aistudio.google.com/apikey](https://aistudio.google.com/apikey)

8. Install Server Dependencies:  
    ```bash
    npm install
    ```

9. Run Server:  
    ```bash
    npm run server
    ```

---

### ✅ Client Setup

1. Open Client folder in VS Code.
2. Add required environment variables for:  
   - Clerk  
   - Neon  
   - Cloudinary  
   - Clipdrop API  
   - Gemini API

3. Install Client Dependencies:  
    ```bash
    npm install
    ```

4. Run Client:  
    ```bash
    npm run dev
    ```

---

## 🎯 Demo

Features demonstration in action:
1. Article Generator → Generate high-quality articles based on user input.  
2. Blog Title Generator → Create creative blog titles from keywords.  
3. Image Generator → Generate stunning AI-based images.  
4. Background Remover → Transparent backgrounds in seconds.  
5. Object Remover → Remove unwanted objects from any image.  
6. Resume Analyzer → Get detailed resume feedback powered by AI.

---

## 📢 Conclusion

**Intelligo.AI** combines the power of modern web technologies and intelligent AI APIs to create a useful, scalable SaaS application.  
It empowers creators, professionals, and developers to automate and simplify content generation and image editing workflows.

---

## 🔗 Links

- Live Demo: [Add your deployed URL here]  
- Source Code: [Add your GitHub Repo link here]

---

## ⚡ Let’s Connect

Feel free to connect with me if you want to know more about the project or discuss ideas around AI-powered SaaS solutions.

---

#### Developed by  
**Vaibhav Singh**

