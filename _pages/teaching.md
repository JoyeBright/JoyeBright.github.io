---
title: "Teaching"
layout: archive
classes: wide
permalink: /teaching/
author_profile: true
excerpt: "Teaching, thesis supervision, and course coordination across artificial intelligence, computer science, and programming."
---

<style>
.teaching-page {
  --teaching-accent: #5685b5;
  --teaching-border: rgba(128, 128, 128, 0.22);
  --teaching-muted: #888;
  --teaching-surface: rgba(128, 128, 128, 0.045);
  font-size: 0.9em;
}

.teaching-intro {
  font-size: 1.05em;
  line-height: 1.8;
  opacity: 0.85;
  margin-bottom: 1.8rem;
}

/* Overview statistics */

.teaching-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
  margin: 1.5rem 0 2.5rem;
}

.teaching-stat {
  text-align: center;
  padding: 20px 10px;
  background: var(--teaching-surface);
  border: 1px solid var(--teaching-border);
  border-radius: 12px;
}

.teaching-stat strong {
  display: block;
  font-size: 1.8em;
  font-weight: 700;
  color: var(--teaching-accent);
}

.teaching-stat span {
  font-size: 0.8em;
  opacity: 0.75;
}

/* Section headings */

.teaching-page h2 {
  margin-top: 2.5rem;
  padding-bottom: 0.6rem;
  border-bottom: 1px solid var(--teaching-border);
  font-size: 1.45em;
}

.teaching-institution {
  margin: 1.6rem 0 0.9rem;
  font-size: 0.76em;
  font-weight: 600;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  opacity: 0.7;
}

.teaching-institution a {
  color: inherit;
  text-decoration: none;
}

/* Course cards */

.teaching-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 14px;
  margin-bottom: 1.5rem;
}

.teaching-card {
  padding: 18px 20px;
  border: 1px solid var(--teaching-border);
  border-radius: 10px;
  background: var(--teaching-surface);
  transition: transform 0.2s ease,
              border-color 0.2s ease,
              box-shadow 0.2s ease;
}

.teaching-card:hover {
  transform: translateY(-3px);
  border-color: var(--teaching-accent);
  box-shadow: 0 5px 16px rgba(0, 0, 0, 0.06);
}

.teaching-card h3 {
  font-size: 1.02em;
  font-weight: 650;
  line-height: 1.45;
  margin: 0 0 8px;
}

.teaching-meta {
  font-size: 0.8em;
  opacity: 0.7;
  line-height: 1.6;
}

.teaching-description {
  font-size: 0.85em;
  line-height: 1.65;
  margin-top: 10px;
  opacity: 0.85;
}

/* Role badges */

.teaching-badge {
  display: inline-block;
  padding: 3px 10px;
  margin: 10px 4px 0 0;
  border-radius: 5px;
  font-size: 0.72em;
  font-weight: 600;
  background: rgba(86, 133, 181, 0.12);
  color: var(--teaching-accent);
}

.teaching-badge.supervision {
  background: rgba(46, 160, 110, 0.12);
  color: #35976d;
}

/* Resource links */

.teaching-links {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 12px;
  font-size: 0.8em;
}

.teaching-links a {
  text-decoration: none !important;
  font-weight: 500;
}

.teaching-links a:hover {
  text-decoration: underline !important;
}

.teaching-links i {
  margin-right: 4px;
}

/* Earlier teaching experience */

.teaching-compact {
  padding: 14px 0;
  border-bottom: 1px solid var(--teaching-border);
}

.teaching-compact:last-child {
  border-bottom: none;
}

.teaching-compact strong {
  font-size: 0.95em;
}

.teaching-compact .teaching-meta {
  margin-top: 4px;
}

/* Responsive layout */

@media (max-width: 700px) {
  .teaching-grid {
    grid-template-columns: 1fr;
  }

  .teaching-card {
    padding: 16px;
  }

  .teaching-stat {
    padding: 14px 6px;
  }

  .teaching-stat span {
    font-size: 0.7em;
  }
}

@media (prefers-reduced-motion: reduce) {
  .teaching-card {
    transition: none;
  }

  .teaching-card:hover {
    transform: none;
  }
}
</style>

<div class="teaching-page">

  <p class="teaching-intro">
    My teaching experience spans artificial intelligence,
    computer science, and programming, with involvement in
    course coordination, curriculum delivery, and master's
    thesis supervision.
  </p>

  <div class="teaching-stats">
    <div class="teaching-stat">
      <strong>8+</strong>
      <span>Academic Courses</span>
    </div>
    <div class="teaching-stat">
      <strong>2</strong>
      <span>MSc Programmes</span>
    </div>
    <div class="teaching-stat">
      <strong>2</strong>
      <span>Universities</span>
    </div>
  </div>

  <!-- THESIS SUPERVISION -->

  <h2>
    <i class="fas fa-graduation-cap"></i>
    Thesis Supervision
  </h2>

  <div class="teaching-grid">

    <div class="teaching-card">
      <h3>Cognitive Science &amp; Artificial Intelligence</h3>
      <div class="teaching-meta">
        Tilburg University &middot; Spring 2026
      </div>
      <span class="teaching-badge supervision">
        MSc Supervision
      </span>
      <div class="teaching-links">
        <a href="https://www.tilburguniversity.edu/education/masters-programs/cognitive-science-and-artificial-intelligence"
           target="_blank" rel="noopener noreferrer">
          <i class="fas fa-external-link-alt"></i>
          Programme details
        </a>
      </div>
    </div>

    <div class="teaching-card">
      <h3>Data Science &amp; Society</h3>
      <div class="teaching-meta">
        Tilburg University &middot; 2022/23 – Present
      </div>
      <span class="teaching-badge supervision">
        MSc Supervision
      </span>
      <div class="teaching-links">
        <a href="https://www.tilburguniversity.edu/education/masters-programs/data-science-and-society"
           target="_blank" rel="noopener noreferrer">
          <i class="fas fa-external-link-alt"></i>
          Programme details
        </a>
      </div>
    </div>

  </div>

  <!-- ACADEMIC TEACHING -->

  <h2>
    <i class="fas fa-chalkboard-teacher"></i>
    Academic Teaching
  </h2>

  <div class="teaching-institution">
    <a href="https://www.tilburguniversity.edu/about/schools/tshd/departments/dca"
       target="_blank" rel="noopener noreferrer">
      Tilburg University
    </a>
    &middot; The Netherlands
  </div>

  <div class="teaching-grid">

    <div class="teaching-card">
      <h3>Advanced Programming for CSAI</h3>
      <div class="teaching-meta">
        2025/26 &middot; Semester 2
      </div>
      <span class="teaching-badge">Co-coordinator</span>
    </div>

    <div class="teaching-card">
      <h3>RS: Reproducibility &amp; Model Deployment</h3>
      <div class="teaching-meta">
        2025/26 &middot; Semester 1, Block 1
      </div>
      <div class="teaching-links">
        <a href="https://cmry.notion.site/Reproducibility-Model-Deployment-Course-Page-250a9a4bdc13804082c7cacc8e2ab2ae"
           target="_blank" rel="noopener noreferrer">
          <i class="fas fa-external-link-alt"></i>
          Course page
        </a>
      </div>
    </div>

    <div class="teaching-card">
      <h3>Programming with C/C++</h3>
      <div class="teaching-meta">
        2021/22 – Present
      </div>
      <span class="teaching-badge">Coordinator</span>
    </div>

  </div>

  <div class="teaching-institution">
    <a href="http://ce.guilan.ac.ir"
       target="_blank" rel="noopener noreferrer">
      University of Guilan
    </a>
    &middot; Iran
  </div>

  <div class="teaching-grid">

    <div class="teaching-card">
      <h3>Principles of Data Mining</h3>
      <div class="teaching-meta">
        2020 &middot; Semester 2
      </div>
    </div>

    <div class="teaching-card">
      <h3>Natural Language Processing</h3>
      <div class="teaching-meta">
        2019 &middot; Semester 1
      </div>
      <div class="teaching-links">
        <a href="https://github.com/JoyeBright/NLP981"
           target="_blank" rel="noopener noreferrer">
          <i class="fab fa-github"></i>
          Course repository
        </a>
      </div>
    </div>

    <div class="teaching-card">
      <h3>Database Lab</h3>
      <div class="teaching-meta">
        2019 &middot; Semester 2
      </div>
      <div class="teaching-links">
        <a href="https://github.com/JoyeBright/DBLab"
           target="_blank" rel="noopener noreferrer">
          <i class="fab fa-github"></i>
          Course repository
        </a>
      </div>
    </div>

    <div class="teaching-card">
      <h3>Operating Systems Lab</h3>
      <div class="teaching-meta">
        2018 &middot; Semesters 1 &amp; 2<br>
        2019 &middot; Semester 2
      </div>
      <div class="teaching-links">
        <a href="https://github.com/JoyeBright/OSLab"
           target="_blank" rel="noopener noreferrer">
          <i class="fab fa-github"></i>
          Course repository
        </a>
      </div>
    </div>

    <div class="teaching-card">
      <h3>Computer Workshop</h3>
      <div class="teaching-meta">
        2017 &middot; Semesters 1 &amp; 2
      </div>
    </div>

  </div>

  <!-- TEACHING ASSISTANT EXPERIENCE -->

  <h2>
    <i class="fas fa-users"></i>
    Teaching Assistant Experience
  </h2>

  <div class="teaching-institution">
    University of Guilan &middot; Iran
  </div>

  <div class="teaching-grid">

    <div class="teaching-card">
      <h3>Natural Language Processing</h3>
      <div class="teaching-meta">2019</div>
      <div class="teaching-description">
        Assessed student-implemented sentiment
        analysis systems.
      </div>
      <div class="teaching-links">
        <a href="https://nlp.guilan.ac.ir/mirroshandel"
           target="_blank" rel="noopener noreferrer">
          <i class="fas fa-user"></i>
          Dr. S. A. Mirroshandel
        </a>
      </div>
    </div>

    <div class="teaching-card">
      <h3>Leading Apprenticeship Programmes</h3>
      <div class="teaching-meta">2018</div>
      <div class="teaching-description">
        Focused on implementing distributed systems
        using the Message Passing Interface (MPI).
      </div>
      <div class="teaching-links">
        <a href="https://staff.guilan.ac.ir/ahmadifar/"
           target="_blank" rel="noopener noreferrer">
          <i class="fas fa-user"></i>
          Dr. Hamidreza AhmadiFar
        </a>
      </div>
    </div>

  </div>

  <!-- ADDITIONAL TEACHING EXPERIENCE -->

  <h2>
    <i class="fas fa-book-open"></i>
    Additional Teaching Experience
  </h2>

  <div class="teaching-institution">
    English Language Education
  </div>

  <div class="teaching-compact">
    <strong>
      IELTS Preparation, American English File (AEF),
      and University Entrance Exam Preparation
    </strong>
    <div class="teaching-meta">
      Dr. Armin and Alborz Foreign Language Institute
      <br>
      Rasht, Iran &middot; 2011–2017
    </div>
  </div>

  <div class="teaching-compact">
    <strong>Daily Conversation</strong>
    <div class="teaching-meta">
      Manesh Educational Complex, Golsar
      <br>
      Rasht, Iran &middot; 2018
    </div>
  </div>

  <div class="teaching-institution">
    Computer Science &amp; Technical Education
  </div>

  <div class="teaching-compact">
    <strong>Web Development &amp; PHP Programming</strong>
    <div class="teaching-meta">
      Gilro.co, Rasht, Iran &middot; 2016–2017
    </div>
  </div>

  <div class="teaching-compact">
    <strong>Fundamentals of Computer Science</strong>
    <div class="teaching-meta">
      Fanikaran (Iran TVTO), Rasht, Iran &middot; 2013
    </div>
  </div>

</div>
