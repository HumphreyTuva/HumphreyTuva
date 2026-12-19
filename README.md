% ============================================================
% Humphrey Tuva Ngalla - Software Engineering CV (merged)
% Compiler: pdflatex
% ============================================================
\documentclass[10pt,a4paper]{article}

\usepackage[a4paper,top=1.25cm,bottom=1.25cm,left=1.8cm,right=1.8cm]{geometry}
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage{parskip}
\usepackage{titlesec}
\usepackage{enumitem}
\usepackage{hyperref}
\usepackage{xcolor}
\usepackage{needspace}

\definecolor{accent}{HTML}{1A56DB}
\definecolor{dark}{HTML}{12122A}
\definecolor{mid}{HTML}{4A4A6A}
\definecolor{soft}{HTML}{6B7280}
\definecolor{headerbg}{HTML}{EEF3FD}

\hypersetup{
  colorlinks=true, urlcolor=accent, linkcolor=accent,
  pdftitle={Humphrey Tuva Ngalla - Software Engineer CV},
  pdfauthor={Humphrey Tuva Ngalla}
}

\pagestyle{empty}
\setlength{\parindent}{0pt}
\setlength{\parskip}{0pt}

\titleformat{\section}
  {\normalsize\bfseries\color{accent}}{}{0em}{\MakeUppercase}
  [\vspace{1pt}\textcolor{accent}{\titlerule[0.9pt]}\vspace{3pt}]
\titlespacing{\section}{0pt}{6pt}{3pt}

\newenvironment{cvlist}{%
  \begin{itemize}[leftmargin=1.1em,itemsep=0.5pt,parsep=0pt,topsep=2pt,
    label={\textcolor{accent}{\footnotesize$\bullet$}}]%
}{\end{itemize}}

\newcommand{\jobentry}[4]{%
  {\small\textbf{\color{dark}#1}}\hfill{\footnotesize\color{accent}\textbf{#4}}\\[-1pt]
  {\footnotesize\textbf{\color{mid}#2}\ \textcolor{soft}{·}\ \textcolor{soft}{#3}}%
}

\newcommand{\projentry}[2]{%
  \textbf{\small\color{dark}#1}\ {\color{soft}\footnotesize|\ }{\footnotesize\color{accent}#2}%
}

\newcommand{\skillrow}[2]{%
  \hangindent=3.0cm \hangafter=1 \noindent
  \makebox[3.0cm][l]{\footnotesize\textbf{\color{mid}#1}}%
  {\footnotesize\color{dark}#2}\par\vspace{2.5pt}%
}

\newcommand{\minorproj}[3]{%
  \hangindent=0.6em \hangafter=1 \noindent
  {\footnotesize\textbf{\color{dark}#1}\ \textcolor{soft}{|}\ \textcolor{accent}{#2}\ \textcolor{soft}{--}\ \color{mid}#3}\par\vspace{2.5pt}%
}

\begin{document}

% ---------- HEADER ----------
\colorbox{headerbg}{%
  \begin{minipage}{\dimexpr\linewidth-2\fboxsep}
    \vspace{6pt}
    \begin{center}
      {\fontsize{23}{27}\selectfont\bfseries\color{dark}HUMPHREY TUVA NGALLA}\\[3pt]
      {\small\bfseries\color{accent}Full-Stack Software Engineer\ \textbar\ Founder, TUVA LABS}\\[2pt]
      {\scriptsize\color{mid}Web \& Mobile Engineering\ \textbullet\ Backend Systems\ \textbullet\ API Integrations\ \textbullet\ Cloud Deployment}\\[5pt]
      {\footnotesize\color{mid}
        \textbf{Nairobi, Kenya}\ \textbar\ \textbf{+254 113 631 232}\ \textbar\
        \href{mailto:humphreytuva2001@gmail.com}{humphreytuva2001@gmail.com}\\[2pt]
        \href{https://www.linkedin.com/in/humphrey-tuva/}{linkedin.com/in/humphrey-tuva}\ \textbar\
        \href{https://github.com/HumphreyTuva}{github.com/HumphreyTuva}\ \textbar\
        \href{https://humphrey.tuvalabs.co.ke}{humphrey.tuvalabs.co.ke}\ \textbar\
        \href{https://tuvalabs.co.ke}{tuvalabs.co.ke}}
    \end{center}
    \vspace{2pt}
    \noindent\textcolor{accent}{\rule{\linewidth}{0.6pt}}
    \vspace{3pt}
    \begin{center}
      {\small\bfseries\color{accent}3+ Years}{\tiny\color{soft}\ Building Software}
      \quad\textcolor{accent!40}{|}\quad
      {\small\bfseries\color{accent}Founder}{\tiny\color{soft}\ TUVA LABS}
      \quad\textcolor{accent!40}{|}\quad
      {\small\bfseries\color{accent}Web + Mobile}{\tiny\color{soft}\ Engineering}
      \quad\textcolor{accent!40}{|}\quad
      {\small\bfseries\color{accent}UniDesk}{\tiny\color{soft}\ Live, Used by Students}
    \end{center}
    \vspace{3pt}
  \end{minipage}%
}

\vspace{3pt}

% ---------- SUMMARY ----------
\section{Professional Summary}

{\small\color{mid}
Full-Stack Software Engineer and Founder of \textbf{TUVA LABS}, with experience designing,
developing, deploying and maintaining web and mobile applications. Skilled in
\textbf{React, Next.js, Python, Django REST Framework, Node.js, NestJS, PostgreSQL} and
\textbf{Android development with Kotlin}. Experienced in system architecture, REST API
development, database design, M-Pesa integrations, authentication, cloud deployment and
production support. Combines hands-on engineering with product development and client
delivery, taking software from requirements through implementation and ongoing maintenance.}

% ---------- SKILLS ----------
\section{Technical Skills}

\skillrow{Languages}{Python \quad TypeScript \quad JavaScript \quad Kotlin \quad Dart \quad SQL \quad (also PHP, Java, C, C++)}
\skillrow{Frontend}{React \quad Next.js \quad Tailwind CSS \quad Framer Motion \quad HTML5 \quad CSS3}
\skillrow{Backend}{Django \quad Django REST Framework \quad Node.js \quad NestJS \quad Prisma \quad REST APIs \quad JWT Authentication}
\skillrow{Mobile}{Android (Kotlin) \quad MVVM \quad Coroutines \& Flow \quad WorkManager \quad Room \quad Flutter (Dart)}
\skillrow{Databases}{PostgreSQL \quad MySQL \quad SQLite \quad Redis \quad Supabase \quad Firebase}
\skillrow{Integrations}{M-Pesa Daraja (STK Push, C2B, callbacks) \quad AI assistants \quad Google OAuth \quad SMS \quad Cloudflare R2}
\skillrow{Infrastructure}{Linux \quad Docker \quad Git \quad GitHub \quad Domains \& DNS \quad Cloud deployment}
\skillrow{Practices}{System architecture \quad Database design \quad Testing \quad Debugging \quad WebSockets \quad Documentation}

% ---------- EXPERIENCE ----------
\section{Experience}

\jobentry{Founder \& Full-Stack Software Engineer}{TUVA LABS}{Nairobi, Kenya}{2023 -- Present}
\begin{cvlist}
  \item Lead the design and delivery of custom websites, web applications, mobile applications and business software for clients and independent product initiatives.
  \item Gather requirements, scope projects, prepare technical proposals and estimates, and manage implementation through deployment and ongoing maintenance.
  \item Architect and develop full-stack systems, including database models, REST APIs, authentication, authorisation, administrative interfaces and third-party integrations.
  \item Integrate M-Pesa STK Push, C2B and callback handling, live in production across UniDesk, Omora and client platforms, and add AI assistants to products.
  \item Manage application deployment, hosting, domains, DNS, environment configuration, Docker and production troubleshooting across client and product systems.
\end{cvlist}

\vspace{3pt}

\jobentry{Full-Stack Web Developer}{Imarika Foundation}{Nairobi, Kenya}{June 2025 -- Present}
\begin{cvlist}
  \item Develop and maintain the organisation's React/Django web platform, resolving frontend issues, backend errors and API problems.
  \item Build responsive leadership dashboards that improve reporting clarity and accessibility for non-technical staff.
\end{cvlist}

% ---------- PROJECTS ----------
\Needspace{9\baselineskip}
\section{Key Projects}

\Needspace{5\baselineskip}
\projentry{UniDesk: University Student Platform}{Next.js \textbullet\ NestJS \textbullet\ Prisma \textbullet\ PostgreSQL \textbullet\ \href{https://unidesk.co.ke}{unidesk.co.ke}}
\begin{cvlist}
  \item Independent student platform built as the sole developer, handling architecture, frontend and backend. Live and actively used by Kenyatta University students.
  \item Evolved from an earlier student-services product into a broader student help centre.
  \item Includes academic resources and past papers, an AI assistant, timetable tools, student procedures, registrar letters, support chat, clubs, a campus marketplace and M-Pesa STK Push payments.
\end{cvlist}

\vspace{2pt}

\Needspace{5\baselineskip}
\projentry{Omora: Multi-Vendor E-Commerce Marketplace}{Next.js \textbullet\ NestJS \textbullet\ Prisma \textbullet\ PostgreSQL \textbullet\ Redis}
\begin{cvlist}
  \item Production-deployed marketplace with seller and administrative interfaces, order management, coupons, logistics workflows and live M-Pesa STK Push payments, built on a modular backend and relational data model.
\end{cvlist}
{\footnotesize\href{https://omoramarketplace.com}{omoramarketplace.com}}\par\vspace{3pt}

\vspace{2pt}

\Needspace{5\baselineskip}
\projentry{Mindfulness Supplies Management System}{React \textbullet\ Django REST Framework \textbullet\ SQLite}
\begin{cvlist}
  \item Client system supporting multi-branch inventory, point of sale, stock transfers, analytics and role-based access. Deployed and in operational use across branches.
\end{cvlist}

\vspace{2pt}

\Needspace{5\baselineskip}
\projentry{PesaIQ: Expense \& Budget Tracker}{Kotlin \textbullet\ Android \textbullet\ Room \textbullet\ MVVM}
\begin{cvlist}
  \item Android app (v1.0.0 released as an APK on GitHub) that turns M-Pesa SMS messages into categorised transactions, with budgeting, spending analytics and CSV export.
  \item Built with MVVM, Room, Coroutines and WorkManager for background processing.
\end{cvlist}

\vspace{2pt}

\Needspace{5\baselineskip}
\projentry{RentTrack: Rent Management}{M-Pesa Daraja \textbullet\ Payments}
\begin{cvlist}
  \item Rent-management application with M-Pesa Daraja payments (STK Push, C2B), callback verification and duplicate-payment prevention.
  \item Handles transaction processing and reconciliation of tenant payments against rent due.
\end{cvlist}

\vspace{2pt}

\Needspace{5\baselineskip}
\projentry{WalkLess: Rental \& Accommodation Platform}{React \textbullet\ Django\ \ \textbullet\ \ In development}
\begin{cvlist}
  \item Current project, successor to an earlier rental platform: accommodation listings, applications, image galleries, QR verification and PDF receipts.
\end{cvlist}

% ---------- ADDITIONAL ----------
\section{Additional Projects}

\minorproj{Multi-Branch Inventory ERP}{Django \textbullet\ React \textbullet\ PostgreSQL}{Inventory and sales management with role-based access across multiple branches, with queries optimised for concurrent transactions.}
\minorproj{SmartSeason: Agricultural Operations Platform}{React \textbullet\ Django REST Framework \textbullet\ SQLite}{Field operations platform with reporting, evidence capture, operational dashboards and data export.}
\minorproj{Clock It Jewellery}{React \textbullet\ Vite \textbullet\ Django REST Framework \textbullet\ Channels}{Jewellery and watch store with M-Pesa till (STK Push) and cash checkout, Google sign-in, real-time chat over WebSockets, a custom admin dashboard, back-in-stock email alerts and an installable PWA. Backend covered by 28 automated tests.}
\minorproj{Campaign Website \& Dashboard}{React \textbullet\ Vite \textbullet\ Tailwind CSS \textbullet\ Django REST Framework}{Live campaign site for a political candidate with M-Pesa STK Push donations and a staff dashboard for content and consent-based supporter records.}
\minorproj{Moreala: Spatial Study App}{Flutter \textbullet\ Supabase \textbullet\ Cloudflare R2}{Mobile study app using the Method of Loci: students capture stop-by-stop photo walkthroughs of campus spaces with pinned notes, flashcards and spaced repetition. Supabase (row-level security, edge functions), R2 media storage and M-Pesa STK Push payments.}
\minorproj{AMOXHomes Platform}{React \textbullet\ Django REST Framework}{Live housing and settlement platform for students and professionals in Malindi and Kilifi, Kenya: \href{https://amoxhomes.com}{amoxhomes.com}.}
\minorproj{M-Pesa Integration Module}{React \textbullet\ Django}{Standalone STK Push module with asynchronous callbacks, payment verification and duplicate-payment protection.}
\minorproj{KUCU Reconciliation}{Financial Reconciliation}{Processes bank statements, categorises transactions and prepares financial reports.}
\minorproj{Hope Educators Management System}{Django}{School information and content management platform.}

% ---------- EDUCATION ----------
\section{Education}

{\small\textbf{\color{dark}BSc Mathematics \& Computer Science}}\hfill{\footnotesize\color{accent}\textbf{Kenyatta University, Nairobi}}

% ---------- LEADERSHIP ----------
\section{Leadership}

\begin{cvlist}
  \item \textbf{Overall Class Representative}, Kenyatta University: represented 200+ students and liaised with faculty.
  \item \textbf{Treasurer}, Information Communication Committee (ICC): managed budgeting and finances for campus ICT activities.
  \item \textbf{Assets Manager}, KUCU: managed inventory and resources for a 500+ member organisation.
\end{cvlist}

\vspace{2pt}
{\color{accent}\rule{\linewidth}{0.8pt}}
\vspace{1pt}
\noindent\hfill{\footnotesize\color{soft}Open to full-time, part-time and contract opportunities\quad\textbullet\quad References available on request}\hfill\mbox{}\par

\end{document}
