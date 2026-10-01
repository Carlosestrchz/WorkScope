# WorkScope

**English** | [Español](README.md)

> Find out what a workplace is really like before accepting the job.

**WorkScope** is a social platform for getting opinions about work environments, leaving reviews, and connecting with current and former coworkers.

![Status](https://img.shields.io/badge/status-in%20planning-yellow)
![License](https://img.shields.io/badge/license-to%20be%20defined-lightgrey)

---

## Table of contents

- [What is WorkScope?](#what-is-workscope)
- [Features](#features)
- [How the AI analysis works](#how-the-ai-analysis-works)
- [Technical architecture](#technical-architecture)
- [Project status and roadmap](#project-status-and-roadmap)
- [Legal and privacy considerations](#legal-and-privacy-considerations)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## What is WorkScope?

It is common to learn about a company's bad practices **after** accepting the job. WorkScope aims to change that: it gathers real experiences from people who have worked (or currently work) at a workplace and presents them clearly, together with an analysis that compares them against Mexico's **Federal Labor Law** (*Ley Federal del Trabajo*).

It combines two ideas:

1. **A professional social network**, similar to LinkedIn, to stay in touch with current and former coworkers.
2. **A workplace rating blog**, which is the core of the project.

---

## Features

### Social network

- User registration and login.
- User profile with work history.
- Connections with coworkers and former coworkers.
- Instant messaging.
- Voice calls.
- Video calls.

> Messaging and calls are available to registered users only.

### Workplace ratings

- Workplace search.
- Any registered user can add a new workplace.
- Rating system from **1 to 5 "thumbs"**.
- Comments about the good and the bad of the workplace.

### AI agent

- General summary of the opinions posted about a workplace.
- Comparison of those opinions against the Federal Labor Law.
- Identification of possible irregularities to inform people considering a job offer.

---

## How the AI analysis works

```
User reviews ──► AI agent ──► General summary
                    │
                    ▼
        Federal Labor Law (Mexico)
                    │
                    ▼
   Possible irregularities flagged to the user
```

1. Users rate and comment on a workplace.
2. The agent collects and summarizes what is being said.
3. It compares those testimonies against the legal information it was trained on.
4. It shows people searching for the company a summary and the possible irregularities detected.

> **Disclaimer:** the agent's analysis is **informational** and based on user opinions. It **does not constitute legal advice** nor proof that a company has violated the law.

---

## Technical architecture

WorkScope is an **online platform** with a centralized backend and two clients: web and mobile.

| Layer | Technology |
|-------|------------|
| Backend | Java + Spring Boot |
| Web frontend | HTML, CSS and JavaScript |
| Mobile app | Flutter (Dart) |
| Database | PostgreSQL |

### To be defined

The following items have not been decided yet and will be documented as they are resolved:

| Area | Pending decision |
|------|------------------|
| Real time | Instant messaging |
| Calls | Voice and video (e.g., WebRTC) |
| AI | Model and training / retrieval strategy over the Federal Labor Law |
| Infrastructure | Deployment and hosting |
| Authentication | Registration, sessions and user verification |

---

## Project status and roadmap

The project is in the **planning stage**.

- [x] Define main stack (Spring Boot, Flutter, web, PostgreSQL)
- [ ] Define real time, calls, AI and infrastructure
- [ ] Design the data model
- [ ] User registration and authentication
- [ ] Profiles and connections between users
- [ ] Workplace registration and search
- [ ] Rating system (1 to 5 thumbs) and comments
- [ ] AI agent: opinion summaries
- [ ] AI agent: comparison against the Federal Labor Law
- [ ] Instant messaging
- [ ] Voice and video calls
- [ ] Content moderation
- [ ] First public release (MVP)

---

## Legal and privacy considerations

Since this is a platform for opinions about companies and people, the following are kept in mind from the design stage:

- **Moderation:** mechanisms to report and review defamatory, false or abusive content.
- **Privacy:** protection of users' personal data in accordance with applicable Mexican regulations.
- **Review anonymity:** defining how visible review authors are, to protect them from retaliation.
- **Content responsibility:** terms of use making clear that reviews are users' opinions.
- **AI usage:** the agent informs; it does not issue legal opinions.

---

## Contributing

The project is at a very early stage. If you have ideas or suggestions, feel free to open an [issue](https://github.com/Carlosestrchz/WorkScope/issues).

---

## License

To be defined.

---

## Author

**Carlos Ignacio Estr...** — [@Carlosestrchz](https://github.com/Carlosestrchz)
