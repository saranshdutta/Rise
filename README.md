<div align="center">

# Rise

**Your career starts here.**

An AI-powered career workspace for students and fresh graduates: resumes, job descriptions, ATS feedback, cover letters and application tracking in one place.

![Status](https://img.shields.io/badge/status-design%20phase-orange)
![Stack](https://img.shields.io/badge/planned%20stack-Next.js%20%7C%20TypeScript%20%7C%20Prisma%20%7C%20MySQL-informational)
![License](https://img.shields.io/badge/license-MIT-green)

</div>

---

> **Project status: design phase.** This repository currently holds the product and engineering specifications for Rise. The application code has not been written yet, and everything below describes the *planned* product.

## The problem

Job hunting as a student means juggling a resume builder, an ATS checker, ChatGPT, a cover-letter generator, LinkedIn, Google Drive, a spreadsheet of applications and a notes app for interview prep. None of these tools talk to each other.

Rise aims to be the single workspace that connects all of it.

## Planned features (Version 1)

| Area | What it will do |
| --- | --- |
| **Accounts and profile** | Register, log in, manage education, skills, experience, certifications and links |
| **Resume management** | Upload PDF or DOCX resumes, parse them, keep several resumes, version history, compare versions |
| **Job descriptions** | Paste or upload a job description and extract required and preferred skills |
| **ATS analysis** | Keyword match, missing skills, weak sections and an ATS score that always comes with an explanation |
| **AI resume suggestions** | Rewrite bullets for clarity, never inventing experience, skills or certifications, and nothing is saved until the user approves it |
| **Cover letters** | Generate an editable cover letter from the profile, resume and job description |
| **Application tracker** | Save jobs, track status, interview dates, outcomes and notes |
| **Dashboard** | Resume health, active applications, interview count and recent activity |
| **Google Drive backup** | Back up selected documents and organise them into folders |
| **Career assistant** | Questions on resumes, ATS, interview prep and skills |

Version 1 targets students and fresh graduates. Chrome extension, automatic job applications, LinkedIn automation, GitHub and portfolio analysis, salary prediction and voice assistants are deliberately out of scope until the core is stable.

## Product principles

- **Transparent:** every AI suggestion comes with its reasoning.
- **Honest:** no fabricated experience and no misleading ATS scores.
- **User in control:** AI output is never persisted without approval.
- **Private:** users can only ever see their own data.

## Planned architecture

Rise is designed as a **modular monolith**: one deployable Next.js app, with each feature as an independent module that shares authentication, the database and the user profile.

```
Browser
   │
Next.js UI
   │
Route Handlers / Server Actions
   │
Business logic ── Auth · Resume · Job · ATS · AI · Tracker · Automation
   │
Prisma ORM
   │
MySQL
   │
External services: Google Drive · AI provider · GitHub API
```

Planned stack: Next.js, TypeScript, Tailwind CSS, shadcn/ui, Framer Motion, Prisma, MySQL, Zod, React Hook Form, Recharts and Lucide. The authentication library will be chosen during implementation. The AI provider sits behind a service interface so it can be swapped later.

## Documents

| File | What it covers |
| --- | --- |
| [`01_Product_Requirements_Document.md`](01_Product_Requirements_Document.md) | Vision, target users, V1 scope, user journey, success metrics |
| [`02_Software_Requirements_Specification.md`](02_Software_Requirements_Specification.md) | Functional and non-functional requirements, constraints, error handling, acceptance criteria |
| [`03_System_Architecture.md`](03_System_Architecture.md) | Layers, modules, folder structure, data flows, security and key architecture decisions |

## Roadmap

- [x] Product requirements
- [x] Software requirements specification
- [x] System architecture
- [ ] Project scaffold (Next.js, Prisma schema, auth)
- [ ] Resume upload and parsing
- [ ] Job description parsing and ATS engine
- [ ] AI suggestions and cover letters
- [ ] Application tracker and dashboard
- [ ] Google Drive backup

## License

Released under the [MIT License](LICENSE).

## Author

**Saransh Dutta** · [GitHub](https://github.com/saranshdutta) · [Portfolio](https://saranshdutta.vercel.app/)
