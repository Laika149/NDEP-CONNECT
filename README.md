
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NDEP CONNECT | Knowledge Today. Safer Choices Tomorrow.</title>

<style>
:root {
    --beige: #F1E8D8;
    --light-beige: #FAF7F0;
    --emerald: #047857;
    --dark-green: #064E3B;
    --black: #171717;
    --white: #FFFFFF;
    --gray: #66645F;
    --border: #D8CCB9;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
    scroll-padding-top: 85px;
}

body {
    font-family: Arial, Helvetica, sans-serif;
    background: var(--light-beige);
    color: var(--black);
    line-height: 1.7;
}

a {
    text-decoration: none;
    color: inherit;
}

.container {
    width: 90%;
    max-width: 1150px;
    margin: auto;
}

/* NAVIGATION */

header {
    background: var(--white);
    position: sticky;
    top: 0;
    z-index: 1000;
    box-shadow: 0 2px 10px #00000012;
}

nav {
    min-height: 75px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
}

.logo {
    font-size: 23px;
    font-weight: 900;
    color: var(--dark-green);
    letter-spacing: 1px;
}

.logo span {
    color: var(--emerald);
}

.nav-links {
    display: flex;
    align-items: center;
    gap: 17px;
}

.nav-links a {
    font-size: 13px;
    font-weight: bold;
    color: var(--black);
}

.nav-links a:hover {
    color: var(--emerald);
}

.menu-btn {
    display: none;
    border: none;
    background: var(--dark-green);
    color: white;
    padding: 10px 15px;
    border-radius: 8px;
    cursor: pointer;
}

/* HERO */

.hero {
    background: linear-gradient(120deg, #064E3B, #022C22);
    color: white;
    padding: 110px 0;
}

.hero-content {
    max-width: 800px;
}

.hero-label {
    color: #D8C7A5;
    font-weight: bold;
    letter-spacing: 3px;
    font-size: 13px;
}

.hero h1 {
    font-size: clamp(45px, 8vw, 85px);
    line-height: 1.05;
    margin: 15px 0;
}

.hero h2 {
    color: #D9C9A9;
    font-size: clamp(17px, 3vw, 24px);
    margin-bottom: 20px;
}

.hero p {
    color: #E9F3ED;
    max-width: 700px;
    margin-bottom: 25px;
}

.btn {
    display: inline-block;
    border: none;
    background: var(--emerald);
    color: white;
    padding: 12px 22px;
    border-radius: 30px;
    font-weight: bold;
    cursor: pointer;
    margin: 5px 5px 5px 0;
}

.btn:hover {
    background: var(--dark-green);
}

.btn-beige {
    background: var(--beige);
    color: var(--dark-green);
}

/* GENERAL SECTIONS */

section {
    padding: 75px 0;
}

.soft {
    background: var(--beige);
}

.kicker {
    color: var(--emerald);
    font-size: 12px;
    font-weight: 900;
    letter-spacing: 3px;
    text-transform: uppercase;
}

.section-title {
    color: var(--dark-green);
    font-size: clamp(28px, 4vw, 43px);
    line-height: 1.2;
    margin: 10px 0 15px;
}

.intro {
    max-width: 760px;
    color: var(--gray);
    margin-bottom: 30px;
}

.grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

.two-column {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 22px;
}

.card {
    background: white;
    border: 1px solid var(--border);
    border-radius: 17px;
    padding: 25px;
    box-shadow: 0 8px 22px #00000008;
}

.card h3 {
    color: var(--dark-green);
    margin-bottom: 10px;
}

.card p,
.card li {
    color: var(--gray);
}

.card ul {
    padding-left: 20px;
}

.card li {
    margin-bottom: 8px;
}

.icon {
    font-size: 30px;
    margin-bottom: 10px;
}

.note {
    background: #FFF6E5;
    border: 1px solid #E8D5AA;
    padding: 17px;
    border-radius: 12px;
    color: #594A2E;
    margin-top: 20px;
}

/* STATISTICS */

.stats {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 15px;
    margin: 25px 0;
}

.stat {
    background: var(--dark-green);
    color: white;
    padding: 25px;
    border-radius: 15px;
}

.stat strong {
    display: block;
    font-size: 36px;
    color: #D8C7A5;
}

.stat span {
    font-size: 14px;
}

/* RESEARCHERS */

.researchers-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 22px;
}

.researcher-card {
    text-align: center;
    background: white;
    border: 1px solid var(--border);
    border-radius: 18px;
    padding: 25px 18px;
    box-shadow: 0 8px 22px #00000008;
}

.photo {
    width: 145px;
    height: 145px;
    margin: 0 auto 15px;
    border-radius: 50%;
    overflow: hidden;
    background: var(--beige);
    border: 5px solid #D8E9DF;
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--dark-green);
    font-size: 30px;
    font-weight: bold;
}

.photo img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: none;
}

.researcher-card h3 {
    font-size: 16px;
    margin: 10px 0;
}

.researcher-link {
    color: var(--dark-green);
    font-weight: 900;
}

.researcher-link:hover {
    color: var(--emerald);
    text-decoration: underline;
}

.upload {
    color: var(--emerald);
    cursor: pointer;
    font-size: 13px;
    font-weight: bold;
}

.upload input {
    display: none;
}

.small-text {
    font-size: 13px;
    color: var(--gray);
}

/* QUIZ */

.quiz-box {
    background: white;
    border: 1px solid var(--border);
    padding: 25px;
    border-radius: 17px;
}

.question {
    font-size: 20px;
    font-weight: bold;
    color: var(--dark-green);
    margin: 20px 0;
}

.option {
    display: block;
    padding: 13px;
    border: 1px solid var(--border);
    border-radius: 10px;
    margin: 10px 0;
    cursor: pointer;
}

.option:hover {
    background: var(--beige);
}

.option input {
    margin-right: 10px;
    accent-color: var(--emerald);
}

.feedback {
    margin-top: 15px;
    padding: 12px;
    border-radius: 10px;
}

.correct {
    background: #E5F5E9;
    color: #17613B;
}

.incorrect {
    background: #FFF0E9;
    color: #8B3D26;
}

.progress {
    background: #E7E2D9;
    height: 9px;
    border-radius: 10px;
    overflow: hidden;
    margin: 15px 0;
}

.progress span {
    display: block;
    height: 100%;
    width: 0;
    background: var(--emerald);
}

/* FLASHCARDS */

.flashcard {
    width: 100%;
    min-height: 220px;
    padding: 25px;
    border: none;
    border-radius: 17px;
    background: linear-gradient(140deg, #064E3B, #047857);
    color: white;
    font-size: 22px;
    font-weight: bold;
    cursor: pointer;
}

.flashcard small {
    display: block;
    color: #E0D2B6;
    font-size: 12px;
    letter-spacing: 2px;
    margin-bottom: 18px;
}

.controls {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
    margin-top: 15px;
}

/* FOOTER */

footer {
    background: var(--black);
    color: white;
    padding: 40px 0;
}

footer p {
    color: #D0D0D0;
    margin-top: 10px;
}

/* RESPONSIVE */

@media(max-width: 850px) {
    .menu-btn {
        display: block;
    }

    .nav-links {
        display: none;
        position: absolute;
        top: 75px;
        left: 0;
        width: 100%;
        background: white;
        padding: 20px;
        flex-direction: column;
        align-items: flex-start;
        box-shadow: 0 5px 10px #00000015;
    }

    .nav-links.show {
        display: flex;
    }

    .grid,
    .researchers-grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .two-column {
        grid-template-columns: 1fr;
    }
}

@media(max-width: 550px) {
    .grid,
    .researchers-grid,
    .stats {
        grid-template-columns: 1fr;
    }

    .hero {
        padding: 75px 0;
    }

    section {
        padding: 55px 0;
    }
}
</style>
</head>

<body>

<!-- NAVIGATION -->

<header>
<nav class="container">

<a href="#home" class="logo">NDEP <span>CONNECT</span></a>

<button class="menu-btn" id="menuBtn">☰ Menu</button>

<div class="nav-links" id="navLinks">
<a href="#home">Home</a>
<a href="#about">About NDEP</a>
<a href="#awareness">Drug Awareness</a>
<a href="#study">The Study</a>
<a href="#findings">Findings</a>
<a href="#support">Support</a>
<a href="#resources">Resources</a>
<a href="#learning">Learning</a>
<a href="#recommendations">Recommendations</a>
<a href="#researchers">Researchers</a>
</div>

</nav>
</header>

<main>

<!-- HOME -->

<section class="hero" id="home">
<div class="container hero-content">

<div class="hero-label">STUDENT INFORMATION AND LEARNING HUB</div>

<h1>NDEP<br>CONNECT</h1>

<h2>Knowledge Today. Safer Choices Tomorrow.</h2>

<p>
Welcome to NDEP CONNECT, a student-friendly educational website
that promotes drug prevention awareness, informed decision-making,
student support, and understanding of the National Drug Education
Program.
</p>

<a href="#about" class="btn">Explore Website</a>
<a href="#learning" class="btn btn-beige">Take the Pop Quiz</a>

</div>
</section>

<!-- ABOUT NDEP -->

<section id="about">
<div class="container">

<div class="kicker">Get Informed</div>
<h2 class="section-title">About the National Drug Education Program</h2>

<p class="intro">
The National Drug Education Program (NDEP) promotes drug prevention
through education, awareness, and student support. It encourages
students to make informed decisions and participate in creating
a safe and supportive learning environment.
</p>

<div class="grid">

<div class="card">
<div class="icon">📘</div>
<h3>Education</h3>
<p>
Build knowledge and understanding of drug prevention concepts,
program objectives, and responsible choices.
</p>
</div>

<div class="card">
<div class="icon">🧭</div>
<h3>Guidance</h3>
<p>
Encourage responsible decision-making, self-efficacy,
and constructive responses to peer pressure.
</p>
</div>

<div class="card">
<div class="icon">🤝</div>
<h3>Student Support</h3>
<p>
Help students identify appropriate offices and support
services for information and assistance.
</p>
</div>

</div>
</div>
</section>

<!-- DRUG AWARENESS -->

<section class="soft" id="awareness">
<div class="container">

<div class="kicker">Know the Basics</div>
<h2 class="section-title">Drug Awareness and Prevention</h2>

<p class="intro">
Drug prevention education helps students understand risks,
strengthen decision-making, and recognize reliable sources
of information and support.
</p>

<div class="two-column">

<div class="card">
<h3>Important Areas of Awareness</h3>
<ul>
<li><b>Program Objectives:</b> Understand what NDEP aims to promote.</li>
<li><b>Drug Prevention Concepts:</b> Learn about prevention and its importance.</li>
<li><b>Available Support Services:</b> Identify the offices and services available in your institution.</li>
</ul>
</div>

<div class="card">
<h3>Make Informed Choices</h3>
<ul>
<li>Think carefully before making decisions.</li>
<li>Recognize and respond responsibly to peer pressure.</li>
<li>Use reliable sources of information.</li>
<li>Seek assistance from appropriate school offices when needed.</li>
</ul>
</div>

</div>
</div>
</section>

<!-- ABOUT THE STUDY -->

<section id="study">
<div class="container">

<div class="kicker">Research Overview</div>
<h2 class="section-title">About the Study</h2>

<p class="intro">
<em>Correlation Between Student Awareness and Perceived
Effectiveness of the NDEP in Selected Private Higher Education
Institutions in Baguio City.</em>
</p>

<div class="two-column">

<div>
<h3>Purpose of the Research</h3>
<p>
The study aimed to determine the level of student awareness
of the National Drug Education Program, assess students'
perceived effectiveness of the program, and examine whether
a significant relationship exists between these variables.
</p>

<br>

<h3>Research Design</h3>
<p>
The researchers used a quantitative descriptive-correlational
research design to describe student awareness and perceived
effectiveness and examine their relationship.
</p>
</div>

<div class="card">
<h3>Study Participants</h3>

<div class="stats">

<div class="stat">
<strong>397</strong>
<span>Respondents</span>
</div>

<div class="stat">
<strong>3</strong>
<span>Institutions</span>
</div>

<div class="stat">
<strong>3</strong>
<span>Academic Programs</span>
</div>

</div>

<p>
The participating institutions were the University of the
Cordilleras (UC), University of Baguio (UB), and Baguio Central
University (BCU).
</p>

<br>

<p>
Respondents included second-, third-, and fourth-year students
from Criminal Justice Education, Nursing, and Teacher Education.
</p>

</div>
</div>
</div>
</section>

<!-- FINDINGS -->

<section class="soft" id="findings">
<div class="container">

<div class="kicker">Research Results</div>
<h2 class="section-title">Research Findings</h2>

<p class="intro">
The findings showed very high student awareness and very high
perceived effectiveness of NDEP among the respondents.
</p>

<div class="stats">

<div class="stat">
<strong>3.43</strong>
<span>Overall Student Awareness · Very High</span>
</div>

<div class="stat">
<strong>3.61</strong>
<span>Perceived Effectiveness · Very High</span>
</div>

<div class="stat">
<strong>0.689</strong>
<span>Spearman's Rho · Strong Positive Relationship</span>
</div>

</div>

<div class="two-column">

<div class="card">
<h3>Student Awareness Indicators</h3>
<p>Drug Prevention Concepts — <b>3.72</b></p>
<p>Knowledge of Program Objectives — <b>3.29</b></p>
<p>Available Support Services — <b>3.26</b></p>
</div>

<div class="card">
<h3>Perceived Effectiveness Indicators</h3>
<p>Self-Efficacy — <b>3.78</b></p>
<p>Campus Safety — <b>3.54</b></p>
<p>Behavioral Guidance — <b>3.52</b></p>
</div>

</div>

<div class="card" style="margin-top:20px">
<h3>Relationship Between Student Awareness and Perceived Effectiveness</h3>

<p>
The Spearman correlation coefficient was <b>0.689</b>,
with a significance value of <b>p &lt; 0.001</b> and
397 respondents.
</p>

<p>
This indicates a strong positive and statistically significant
relationship between student awareness and perceived
effectiveness of NDEP.
</p>

<div class="note">
<b>Important Interpretation:</b> Correlation does not establish
causation. The findings represent student awareness and
perceptions and do not independently prove actual behavior
change or program implementation.
</div>
</div>

<br>

<p class="intro">
The study found no significant differences between institutions.
Awareness did not significantly differ by academic program.
Perceived effectiveness differed between Criminal Justice
Education and Nursing students, with Nursing students reporting
higher ratings. Differences were also found across year levels,
with third-year respondents comparatively lower.
</p>

</div>
</section>

<!-- SUPPORT SERVICES -->

<section id="support">
<div class="container">

<div class="kicker">Know Where to Ask</div>
<h2 class="section-title">Student Support Services</h2>

<p class="intro">
Students who need information or assistance should identify
the appropriate office in their institution and follow its
official procedures.
</p>

<div class="grid">

<div class="card">
<div class="icon">🧑‍🏫</div>
<h3>Guidance and Counseling Office</h3>
<p>
A possible point of contact for guidance, counseling information,
and student support.
</p>
</div>

<div class="card">
<div class="icon">🏫</div>
<h3>Student Affairs Office</h3>
<p>
May provide information about student development programs,
NDEP activities, and designated contacts.
</p>
</div>

<div class="card">
<div class="icon">📍</div>
<h3>NDEP Coordinator</h3>
<p>
Ask your institution who coordinates NDEP activities and where
official information is published.
</p>
</div>

</div>

<div class="note">
This is an educational website project, not an official
university service directory. Verify office names, contact
details, confidentiality rules, and referral procedures
through official institutional channels.
</div>

</div>
</section>

<!-- RESOURCES -->

<section class="soft" id="resources">
<div class="container">

<div class="kicker">Learning Materials</div>
<h2 class="section-title">Student Resources</h2>

<p class="intro">
This section provides space for approved educational materials
and official information about drug prevention.
</p>

<div class="grid">

<div class="card">
<div class="icon">📄</div>
<h3>NDEP Information Sheets</h3>
<p>
Add institution-approved information sheets and educational
materials here.
</p>
</div>

<div class="card">
<div class="icon">📚</div>
<h3>Drug Prevention Materials</h3>
<p>
Provide approved learning materials, awareness resources,
and educational references.
</p>
</div>

<div class="card">
<div class="icon">🔗</div>
<h3>Official School Resources</h3>
<p>
Add verified links to official school websites, policies,
and support information.
</p>
</div>

</div>
</div>
</section>

<!-- INTERACTIVE LEARNING -->

<section id="learning">
<div class="container">

<div class="kicker">Learn by Doing</div>
<h2 class="section-title">Interactive Learning</h2>

<p class="intro">
Test your knowledge through the NDEP Pop Quiz and review
important information using interactive flashcards.
</p>

<div class="two-column">

<!-- QUIZ -->

<div class="quiz-box">

<h3>NDEP Pop Quiz</h3>
<p id="questionCount">Question 1 of 5</p>

<div class="progress">
<span id="progressBar"></span>
</div>

<div id="quizArea">

<div class="question" id="question"></div>

<div id="options"></div>

<div id="feedback" aria-live="polite"></div>

<div class="controls">
<button class="btn" id="checkBtn">Check Answer</button>
<button class="btn btn-beige" id="nextBtn" disabled>Next Question</button>
</div>

</div>

<div id="quizResult" hidden></div>

</div>

<!-- FLASHCARDS -->

<div class="quiz-box">

<h3>NDEP Flashcards</h3>

<p class="small-text">
Click the card or reveal button to see the answer.
</p>

<br>

<button class="flashcard" id="flashcard">
<small id="flashLabel">QUESTION · 1 / 7</small>
<span id="flashText">What is NDEP?</span>
</button>

<div class="controls">
<button class="btn btn-beige" id="previousCard">Previous</button>
<button class="btn" id="revealCard">Reveal Answer</button>
<button class="btn btn-beige" id="nextCard">Next</button>
<button class="btn btn-beige" id="resetCards">Reset</button>
</div>

</div>
</div>
</div>
</section>

<!-- RECOMMENDATIONS -->

<section class="soft" id="recommendations">
<div class="container">

<div class="kicker">Moving Forward</div>
<h2 class="section-title">Recommendations and Action Plan</h2>

<p class="intro">
The following recommendations aim to improve student awareness,
accessibility of information, participation, and continuous
assessment of NDEP.
</p>

<div class="grid">

<div class="card">
<h3>1. Quick-Access Information Hub</h3>
<p>
Provide centralized access to program objectives, activities,
support services, and referral information.
</p>
</div>

<div class="card">
<h3>2. Knowledge-to-Action Activities</h3>
<p>
Conduct semester-based discussions, activities, and exercises
that encourage responsible decision-making.
</p>
</div>

<div class="card">
<h3>3. Confidential Referral Guide</h3>
<p>
Provide verified information about where students can
request assistance and guidance.
</p>
</div>

<div class="card">
<h3>4. Continuous Year-Level Engagement</h3>
<p>
Maintain NDEP activities across year levels, with attention
to the comparatively lower third-year results.
</p>
</div>

<div class="card">
<h3>5. Awareness and Accessibility Check</h3>
<p>
Assess students' understanding of program objectives,
activities, offices, and available services.
</p>
</div>

<div class="card">
<h3>6. Student Feedback Mechanism</h3>
<p>
Gather student feedback and use it to identify areas
for improvement.
</p>
</div>

<div class="card">
<h3>7. Periodic Institutional Review</h3>
<p>
Review NDEP activities, participation, materials,
personnel, and support services.
</p>
</div>

<div class="card">
<h3>8. Future Research</h3>
<p>
Include additional institutions and complementary
research methods in future studies.
</p>
</div>

</div>
</div>
</section>

<!-- ABOUT THE RESEARCHERS -->

<section id="researchers">
<div class="container">

<div class="kicker">The Research Team</div>
<h2 class="section-title">About the Researchers</h2>

<p class="intro">
Meet the researchers behind the study. Click a researcher's
name to visit their individual profile page.
</p>

<div class="researchers-grid" id="researchersGrid"></div>

<p class="small-text" style="margin-top:20px">
To add a researcher photo, select the Upload Photo option.
The selected image will be previewed locally in your browser.
This upload preview does not publish the image to a server.
</p>

</div>
</section>

<!-- REFERENCES -->

<section class="soft" id="references">
<div class="container">

<div class="kicker">Academic Basis</div>
<h2 class="section-title">References and Acknowledgment</h2>

<div class="card">

<h3>Research Basis</h3>

<p>
The content of this educational website is based on the research
entitled <em>Correlation Between Student Awareness and Perceived
Effectiveness of the NDEP in Selected Private Higher Education
Institutions in Baguio City.</em>
</p>

<br>

<h3>Acknowledgment</h3>

<p>
The researchers acknowledge the guidance of Dr. Debbie Karyle F.
Arquero and express their appreciation to Mr. Placido V. Abuan III,
their families, friends, respondents, and all individuals who
supported the completion of the study.
</p>

</div>

<div class="note">
Before publication, complete the formal reference list using
the thesis bibliography and verify legal or policy references
against official sources. Share downloadable materials only
with permission.
</div>

</div>
</section>

</main>

<!-- FOOTER -->

<footer>
<div class="container">

<div class="logo" style="color:white">
NDEP <span>CONNECT</span>
</div>

<p>Knowledge Today. Safer Choices Tomorrow.</p>

<p>
Educational Website Project · Baguio City, Philippines
</p>

<p>© <span id="year"></span> NDEP CONNECT. All Rights Reserved.</p>

</div>
</footer>

<script>

/* CURRENT YEAR */

document.getElementById("year").textContent =
new Date().getFullYear();


/* MOBILE MENU */

const menuBtn = document.getElementById("menuBtn");
const navLinks = document.getElementById("navLinks");

menuBtn.addEventListener("click", function() {
    navLinks.classList.toggle("show");
});

document.querySelectorAll(".nav-links a").forEach(link => {
    link.addEventListener("click", () => {
        navLinks.classList.remove("show");
    });
});


/* RESEARCHER PROFILES */

const researchers = [
    {
        name: "LAIKA MEITCH T. BIYONG",
        file: "biyong..jpg"
    },
    {
        name: "RANNIE N. BUSILAN",
        file: "busilan.html.jpg"
    },
    {
        name: "ARSEN RYLIE A. DE LEON",
        file: "deleon.html.jpg"
    },
    {
        name: "JERIZA G. LAPLANA",
        file: "laplana.html.jpg"
    },
    {
        name: "MA. ELAINE P. TE-OD",
        file: "teod.html.jpg"
    },
    {
        name: "ALYZSA FE P. TILA",
        file: "tila.html.jpg"
    }
];

const researchersGrid =
document.getElementById("researchersGrid");

researchers.forEach(researcher => {

    const card = document.createElement("article");
    card.className = "researcher-card";

    const photo = document.createElement("div");
    photo.className = "photo";

    const initials = document.createElement("span");

    initials.textContent = researcher.name
        .split(" ")
        .filter(word => word.length > 0)
        .slice(0, 2)
        .map(word => word[0])
        .join("");

    const img = document.createElement("img");
    img.alt = "Photo of " + researcher.name;

    photo.appendChild(img);
    photo.appendChild(initials);

    const uploadLabel = document.createElement("label");
    uploadLabel.className = "upload";
    uploadLabel.textContent = "＋ Upload Photo";

    const input = document.createElement("input");
    input.type = "file";
    input.accept = "image/*";

    input.addEventListener("change", function(event) {

        const file = event.target.files[0];

        if (file && file.type.startsWith("image/")) {

            img.src = URL.createObjectURL(file);
            img.style.display = "block";
            initials.style.display = "none";

        }

    });

    uploadLabel.appendChild(input);

    const heading = document.createElement("h3");

    const link = document.createElement("a");
    link.href = researcher.file;
    link.textContent = researcher.name;
    link.className = "researcher-link";

    heading.appendChild(link);

    const description = document.createElement("p");
    description.className = "small-text";
    description.textContent =
        "BS Criminology · University of the Cordilleras";

    card.appendChild(photo);
    card.appendChild(uploadLabel);
    card.appendChild(heading);
    card.appendChild(description);

    researchersGrid.appendChild(card);

});


/* POP QUIZ */

const questions = [

    {
        question: "What is the main purpose of NDEP?",
        options: [
            "Promote drug prevention through education and awareness",
            "Replace all student support services",
            "Focus only on academic grades",
            "Limit student participation"
        ],
        answer: 0,
        explanation:
        "NDEP promotes drug prevention through education, awareness, and student support services."
    },

    {
        question: "Which office may provide guidance information?",
        options: [
            "Registrar only",
            "Guidance and Counseling Office",
            "Canteen office",
            "Library cashier"
        ],
        answer: 1,
        explanation:
        "The Guidance and Counseling Office may provide guidance and information about available support."
    },

    {
        question: "What is a responsible response to peer pressure?",
        options: [
            "Decide without thinking",
            "Follow the group automatically",
            "Practice responsible decision-making and seek support",
            "Avoid reliable information"
        ],
        answer: 2,
        explanation:
        "Responsible decision-making and seeking appropriate support are important parts of prevention education."
    },

    {
        question: "Which are the study's student awareness indicators?",
        options: [
            "Campus safety, self-efficacy, and attendance",
            "Program objectives, drug prevention concepts, and available support services",
            "Grades, attendance, and facilities",
            "Behavioral guidance, campus safety, and self-efficacy"
        ],
        answer: 1,
        explanation:
        "The study measured awareness through program objectives, drug prevention concepts, and available support services."
    },

    {
        question: "What did the study find about awareness and perceived effectiveness?",
        options: [
            "No relationship",
            "A strong positive and statistically significant relationship",
            "Proof of causation",
            "A negative relationship"
        ],
        answer: 1,
        explanation:
        "The study reported rho = 0.689 and p < 0.001. This indicates an association, not proof of causation."
    }

];

let currentQuestion = 0;
let score = 0;
let answered = false;

const questionElement =
document.getElementById("question");

const optionsElement =
document.getElementById("options");

const feedbackElement =
document.getElementById("feedback");

const checkBtn =
document.getElementById("checkBtn");

const nextBtn =
document.getElementById("nextBtn");

function showQuestion() {

    answered = false;

    const q = questions[currentQuestion];

    document.getElementById("questionCount").textContent =
        "Question " + (currentQuestion + 1) +
        " of " + questions.length;

    document.getElementById("progressBar").style.width =
        (currentQuestion / questions.length * 100) + "%";

    questionElement.textContent = q.question;

    optionsElement.innerHTML = "";

    q.options.forEach((option, index) => {

        const label = document.createElement("label");
        label.className = "option";

        const radio = document.createElement("input");
        radio.type = "radio";
        radio.name = "answer";
        radio.value = index;

        const span = document.createElement("span");
        span.textContent = option;

        label.appendChild(radio);
        label.appendChild(span);

        optionsElement.appendChild(label);

    });

    feedbackElement.textContent = "";
    feedbackElement.className = "";

    checkBtn.disabled = false;
    nextBtn.disabled = true;

    nextBtn.textContent =
        currentQuestion === questions.length - 1
        ? "See Results"
        : "Next Question";

}

checkBtn.addEventListener("click", function() {

    if (answered) return;

    const selected =
    document.querySelector('input[name="answer"]:checked');

    if (!selected) {

        feedbackElement.textContent =
            "Please select an answer first.";

        feedbackElement.className = "feedback incorrect";

        return;

    }

    answered = true;

    const correct =
        Number(selected.value) ===
        questions[currentQuestion].answer;

    if (correct) score++;

    feedbackElement.textContent =
        (correct ? "Correct! " : "Not quite. ") +
        questions[currentQuestion].explanation;

    feedbackElement.className =
        "feedback " + (correct ? "correct" : "incorrect");

    document.querySelectorAll('input[name="answer"]')
    .forEach(input => input.disabled = true);

    checkBtn.disabled = true;
    nextBtn.disabled = false;

});

nextBtn.addEventListener("click", function() {

    if (currentQuestion < questions.length - 1) {

        currentQuestion++;
        showQuestion();

    } else {

        document.getElementById("quizArea").hidden = true;

        const result = document.getElementById("quizResult");
        result.hidden = false;

        result.innerHTML = `
            <h3>Quiz Completed!</h3>
            <p>You scored <b>${score} out of ${questions.length}</b>.</p>
            <p>${
                score === 5
                ? "Excellent work!"
                : score >= 3
                ? "Good effort! Review the flashcards to strengthen your knowledge."
                : "Keep learning and try again."
            }</p>
            <button class="btn" id="retryBtn">Try Again</button>
        `;

        document.getElementById("progressBar").style.width = "100%";

        document.getElementById("retryBtn")
        .addEventListener("click", function() {

            currentQuestion = 0;
            score = 0;

            result.hidden = true;
            document.getElementById("quizArea").hidden = false;

            showQuestion();

        });

    }

});

showQuestion();


/* FLASHCARDS */

const flashcards = [

    [
        "What is NDEP?",
        "The National Drug Education Program promotes drug prevention through education, awareness, and student support services."
    ],

    [
        "What is drug prevention education?",
        "Education that helps students understand prevention concepts and make informed, responsible choices."
    ],

    [
        "What is self-efficacy?",
        "A student's confidence in applying knowledge and making responsible choices."
    ],

    [
        "Where may students seek guidance?",
        "Students may approach their institution's Guidance and Counseling Office or another designated official support office."
    ],

    [
        "What was the overall student-awareness mean?",
        "3.43, interpreted as Very High student awareness."
    ],

    [
        "What was the perceived-effectiveness mean?",
        "3.61, interpreted as Very High perceived effectiveness."
    ],

    [
        "What was the correlation result?",
        "Spearman's rho = 0.689, p < 0.001. This indicates a strong positive and statistically significant relationship. Correlation does not prove causation."
    ]

];

let cardIndex = 0;
let showingAnswer = false;

function displayCard() {

    document.getElementById("flashLabel").textContent =
        (showingAnswer ? "ANSWER" : "QUESTION") +
        " · " + (cardIndex + 1) +
        " / " + flashcards.length;

    document.getElementById("flashText").textContent =
        flashcards[cardIndex][showingAnswer ? 1 : 0];

    document.getElementById("revealCard").textContent =
        showingAnswer ? "Show Question" : "Reveal Answer";

}

function flipCard() {

    showingAnswer = !showingAnswer;
    displayCard();

}

document.getElementById("flashcard")
.addEventListener("click", flipCard);

document.getElementById("revealCard")
.addEventListener("click", flipCard);

document.getElementById("previousCard")
.addEventListener("click", function() {

    cardIndex =
        (cardIndex + flashcards.length - 1) %
        flashcards.length;

    showingAnswer = false;
    displayCard();

});

document.getElementById("nextCard")
.addEventListener("click", function() {

    cardIndex =
        (cardIndex + 1) % flashcards.length;

    showingAnswer = false;
    displayCard();

});

document.getElementById("resetCards")
.addEventListener("click", function() {

    cardIndex = 0;
    showingAnswer = false;
    displayCard();

});

displayCard();

</script>

</body>
</html>
