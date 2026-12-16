<h1 align="center">Lekhit Zambre</h1>
<p align="center">
  <strong>Backend Developer</strong> &nbsp;·&nbsp; Python & FastAPI &nbsp;·&nbsp; Mumbai, India
</p>
<p align="center">
  <a href="https://portfolio-smoky-ten-72.vercel.app/"><strong>Portfolio ↗</strong></a> &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/lekhit-zambre-19610a28b/">LinkedIn</a> &nbsp; / &nbsp;
  <a href="mailto:zlekhit@gmail.com">Email</a>
</p>I'm a final-year IT student at Shah & Anchor Kutchhi Engineering College. I build APIs and small ML applications. My favorite part is figuring out what happens after someone clicks a button — who can access the data, where it goes, and how to explain the result.

Open to backend engineering internships and full-time roles.
Selected work
Project	What it does	Built with
Analyze Your Resume · Demo ↗	Compares a PDF resume with a job description and highlights skills the resume may be missing.	FastAPI, MySQL, scikit-learn, React
Task Dashboard · Demo ↗	Gives each user a private task list with search, status filters and progress tracking.	FastAPI, Pydantic, SQLite, JavaScript
Solar Power Predictor	Estimates solar power output in kilowatts from location and weather inputs.	Python, Random Forest, Streamlit


<details>
<summary><strong>Under the hood · Three design decisions</strong></summary>Why show more than a resume score?
TF-IDF and cosine similarity measure how closely two texts match. A score alone can't tell you what to revise, so the app also lists skills it found in the job description but couldn't find in the resume.
What if two users request the same task ID?
The API checks the signed-in user's identity and task ownership on each request. Knowing the ID alone doesn't give another user access.
Why leave cloud cover out of the form?
The predictor estimates solar irradiance from location, temperature and humidity. That's one less input to look up, but the estimate can be less reliable when cloud cover changes.
</details>My stack
- Backend   Python FastAPI Pydantic SQLAlchemy
- Data   SQL MySQL SQLite MongoDB
- Machine learning   scikit-learn TF-IDF Random Forest
- Web   JavaScript React Node.js Express
- Tools & deployment   Git GitHub Swagger UI Render Vercel
