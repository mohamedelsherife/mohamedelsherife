<p>
  <a href="https://mohamedelsherife.github.io/Mohamed-Elsherife.github.io/">
    <picture>
      <source media="(max-width: 600px)" srcset="assets/hero-mobile.svg">
      <img src="assets/hero.svg" width="100%" alt="Mohamed Ramy Elsherife. Software Engineering Student, Aspiring Software Engineer. I build web applications, test them, and automate the path to production.">
    </picture>
  </a>
</p>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0F2544?style=for-the-badge)](https://www.linkedin.com/in/mohamed-elsherife-6574ab384/) [![Email](https://img.shields.io/badge/Email-0F2544?style=for-the-badge&logo=gmail&logoColor=38BDF8)](mailto:mohammedelsherife@gmail.com) [![Portfolio](https://img.shields.io/badge/Portfolio-0F2544?style=for-the-badge)](https://mohamedelsherife.github.io/Mohamed-Elsherife.github.io/)

I'm a Software Engineering student at the Libyan International Medical University in Benghazi, Libya. I work mostly on Laravel back ends, and on the containers, infrastructure code and pipelines that get software running somewhere other than my laptop.

I care about what happens when things go wrong: two students taking the last seat, a login form being hammered, a release that fails its health check. I try to handle those cases in the code and cover them with tests.

## About me

- **Education:** Software Engineering at LIMU, GPA 3.91, expected graduation 2027.
- **Experience:** Intern at Tatweer Research, August to September 2025. I trained in Python, built an Amazon data dashboard, and wrote a customer chatbot for Arriada Group Store.
- **Interests:** back-end development, cloud infrastructure, and practical, scalable applications.
- **Goal:** to join an engineering team where I can ship production software and learn from experienced engineers.

<img src="assets/divider.svg" width="100%" alt="">

## Featured projects

<p>
  <a href="https://github.com/mohamedelsherife/cloudscale-final">
    <picture>
      <source media="(max-width: 600px)" srcset="assets/cloudscale-mobile.svg">
      <img src="assets/cloudscale.svg" width="100%" alt="CloudScale pipeline: push, build, test, publish, approve, deploy to AKS">
    </picture>
  </a>
</p>

**CloudScale** is a Node.js service on Azure Kubernetes Service. Each push builds the image and tests its health endpoint. On `main`, the image is then published and waits for approval before it is deployed.

- Terraform provisions the registry and a two-node cluster. The cluster pulls images through a role assignment, so no registry password is stored.
- Three replicas run behind a load balancer, with liveness and readiness probes.
- **My part in a team of three:** the Express app and health endpoint, the Dockerfile, and the architecture diagram. In the [earlier VM-based version](https://github.com/mohamedelsherife/CloudScale), I wrote the Terraform for the Azure network, virtual machine and remote state.

`Azure` `Kubernetes` `Terraform` `Docker` `GitHub Actions` `Node.js` · **[View repository](https://github.com/mohamedelsherife/cloudscale-final)**

<p>
  <a href="https://github.com/mohamedelsherife/Movie-rating-website">
    <picture>
      <source media="(max-width: 600px)" srcset="assets/movie-rating-mobile.svg">
      <img src="assets/movie-rating.svg" width="100%" alt="Movie Rating Website flow: sign in, browse, rate, review, moderate">
    </picture>
  </a>
</p>

**Movie Rating Website** is a full-stack Laravel 13 application where members rate and review movies and TV series, and administrators manage the catalogue.

- Members sign in with a password or Google OAuth. Member logins are rate limited, and administrators use a separate guard.
- Policies decide who can edit or delete a comment: authors manage their own, and administrators can only remove them.
- More than 130 Pest feature tests cover authentication, the catalogue, ratings and moderation.

`PHP` `Laravel` `MySQL` `Tailwind CSS` `Vite` `Pest` · **[View repository](https://github.com/mohamedelsherife/Movie-rating-website)**

<p>
  <a href="https://github.com/mohamedelsherife/yahay">
    <picture>
      <source media="(max-width: 600px)" srcset="assets/student-system-mobile.svg">
      <img src="assets/student-system.svg" width="100%" alt="Student Information System flow: choose, lock, check, enroll, grade">
    </picture>
  </a>
</p>

**Student Information System** is a Laravel application with an admin area for courses, groups and results, and a portal where students register for courses and see their grades.

- Registration locks the course group inside a database transaction, designed to stop simultaneous requests from taking the same last seat.
- Lecture times are compared across a student's courses, and a clash is rejected with a message naming both lectures.
- Feature tests cover access control, enrollment, results and the student portal.

`PHP` `Laravel` `Eloquent` `SQLite` `Pest` · **[View repository](https://github.com/mohamedelsherife/yahay)**

<p>
  <a href="https://github.com/mohamedelsherife/1954-Census-Digitization-Project-second-version">
    <picture>
      <source media="(max-width: 600px)" srcset="assets/census-mobile.svg">
      <img src="assets/census.svg" width="100%" alt="1954 Census pipeline: scan, threshold, denoise, deskew, detect table, Arabic OCR">
    </picture>
  </a>
</p>

**1954 Census Digitization** is a team training project, still in progress, that aims to turn scanned Arabic census pages into structured data.

- The pages mix printed text, handwriting, table lines and decades of wear, so each scan is cleaned before any text is read.
- **My part:** the OpenCV preprocessing (thresholding, noise removal, cropping and deskewing) and the first Tesseract OCR pass. Recognition accuracy is the open problem.

`Python` `OpenCV` `NumPy` `Tesseract` · **[View repository](https://github.com/mohamedelsherife/1954-Census-Digitization-Project-second-version)**

**Also worth a look:** [DevOpsHub](https://github.com/mohamedelsherife/DevOpsHub), two Node.js services sharing a persistent Redis store through Docker Compose, and [FitPulse](https://github.com/mohamedelsherife/FitPulse), a multi-page gym website in HTML, CSS and JavaScript.

<img src="assets/divider.svg" width="100%" alt="">

## Technical skills

| Area | Technologies |
| :--- | :--- |
| **Languages** | ![Python](https://img.shields.io/badge/Python-0F2544?style=flat-square&logo=python&logoColor=38BDF8) ![PHP](https://img.shields.io/badge/PHP-0F2544?style=flat-square&logo=php&logoColor=38BDF8) ![JavaScript](https://img.shields.io/badge/JavaScript-0F2544?style=flat-square&logo=javascript&logoColor=38BDF8) ![Java](https://img.shields.io/badge/Java-0F2544?style=flat-square&logo=openjdk&logoColor=38BDF8) ![C++](https://img.shields.io/badge/C%2B%2B-0F2544?style=flat-square&logo=cplusplus&logoColor=38BDF8) |
| **Frontend** | ![HTML5](https://img.shields.io/badge/HTML5-0F2544?style=flat-square&logo=html5&logoColor=38BDF8) ![CSS3](https://img.shields.io/badge/CSS3-0F2544?style=flat-square&logo=css&logoColor=38BDF8) ![Bootstrap](https://img.shields.io/badge/Bootstrap-0F2544?style=flat-square&logo=bootstrap&logoColor=38BDF8) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-0F2544?style=flat-square&logo=tailwindcss&logoColor=38BDF8) ![Blade](https://img.shields.io/badge/Blade-0F2544?style=flat-square) |
| **Backend** | ![Laravel](https://img.shields.io/badge/Laravel-0F2544?style=flat-square&logo=laravel&logoColor=38BDF8) ![Node.js](https://img.shields.io/badge/Node.js-0F2544?style=flat-square&logo=nodedotjs&logoColor=38BDF8) ![Express](https://img.shields.io/badge/Express-0F2544?style=flat-square&logo=express&logoColor=38BDF8) |
| **Databases** | ![MySQL](https://img.shields.io/badge/MySQL-0F2544?style=flat-square&logo=mysql&logoColor=38BDF8) ![SQL Server](https://img.shields.io/badge/SQL%20Server-0F2544?style=flat-square) ![SQLite](https://img.shields.io/badge/SQLite-0F2544?style=flat-square&logo=sqlite&logoColor=38BDF8) ![Redis](https://img.shields.io/badge/Redis-0F2544?style=flat-square&logo=redis&logoColor=38BDF8) |
| **Cloud and DevOps** | ![Docker](https://img.shields.io/badge/Docker-0F2544?style=flat-square&logo=docker&logoColor=38BDF8) ![Terraform](https://img.shields.io/badge/Terraform-0F2544?style=flat-square&logo=terraform&logoColor=38BDF8) ![Azure](https://img.shields.io/badge/Azure-0F2544?style=flat-square) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-0F2544?style=flat-square&logo=githubactions&logoColor=38BDF8) |
| **Data** | ![Pandas](https://img.shields.io/badge/Pandas-0F2544?style=flat-square&logo=pandas&logoColor=38BDF8) ![NumPy](https://img.shields.io/badge/NumPy-0F2544?style=flat-square&logo=numpy&logoColor=38BDF8) ![Streamlit](https://img.shields.io/badge/Streamlit-0F2544?style=flat-square&logo=streamlit&logoColor=38BDF8) ![OpenCV](https://img.shields.io/badge/OpenCV-0F2544?style=flat-square&logo=opencv&logoColor=38BDF8) ![Power BI](https://img.shields.io/badge/Power%20BI-0F2544?style=flat-square) |
| **Tools** | ![Git](https://img.shields.io/badge/Git-0F2544?style=flat-square&logo=git&logoColor=38BDF8) ![GitHub](https://img.shields.io/badge/GitHub-0F2544?style=flat-square&logo=github&logoColor=38BDF8) ![Pest](https://img.shields.io/badge/Pest-0F2544?style=flat-square) ![Composer](https://img.shields.io/badge/Composer-0F2544?style=flat-square&logo=composer&logoColor=38BDF8) ![Vite](https://img.shields.io/badge/Vite-0F2544?style=flat-square&logo=vite&logoColor=38BDF8) |

## Currently learning

- **Kubernetes:** deployments, health probes and rollouts, building on CloudScale.
- **Infrastructure as code:** Terraform on Azure, with reviewed plans and remote state.
- **Laravel in depth:** authorization, transactions and feature testing.
- **Document recognition:** OCR and handwriting recognition for Arabic text.

## GitHub activity

<p align="center">
  <img height="165" align="top" src="https://github-readme-stats.shion.dev/api?username=mohamedelsherife&hide_rank=true&hide=stars,issues&line_height=34&show_icons=true&bg_color=0A1428&title_color=38BDF8&text_color=CBD5E1&icon_color=38BDF8&border_color=1E3A5F&disable_animations=true" alt="GitHub contribution statistics">
  <img height="165" align="top" src="https://github-readme-stats.shion.dev/api/top-langs/?username=mohamedelsherife&layout=compact&langs_count=6&bg_color=0A1428&title_color=38BDF8&text_color=CBD5E1&icon_color=38BDF8&border_color=1E3A5F&disable_animations=true" alt="Most used languages">
</p>

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=mohamedelsherife&bg_color=0A1428&color=CBD5E1&title_color=38BDF8&line=38BDF8&point=7DD3FC&area=true&area_color=2563EB&hide_border=true&radius=8" alt="Contribution activity over the last month">

<img src="assets/divider.svg" width="100%" alt="">

## Contact

I'm glad to hear about internships, junior roles and projects to collaborate on. [Email](mailto:mohammedelsherife@gmail.com) or [LinkedIn](https://www.linkedin.com/in/mohamed-elsherife-6574ab384/) is the best way to reach me.
