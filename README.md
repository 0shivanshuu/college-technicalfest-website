# 🎓 College TechFest Website
### Plan • Build • Celebrate

A collaborative web platform for planning, promoting, and managing a college technical festival. The website gives students one place to discover events, explore schedules, register for activities, and receive fest updates. It also provides organizers with a structured way to manage events and registrations.

> **Project type:** Academic team project  
> **Repository:** `college-techfest-website`  
> **Suggested stack:** React + Node.js + Express + MongoDB  
> **Status:** Update this section as your team progresses.

---

## 📌 1. Project Overview

A college tech fest usually involves multiple events, participants, schedules, venues, volunteers, and announcements. When this information is scattered across posters, messages, and spreadsheets, students may find it difficult to get accurate updates and organizers may struggle to coordinate registrations.

The College TechFest Website aims to solve this by providing a central, easy-to-use platform.

### Main goals

- Publish fest information, event details, dates, venues, and rules.
- Allow students to browse events and register online.
- Give organizers a way to create and update event information.
- Keep participants informed through announcements.
- Make the experience usable on desktop, tablet, and mobile.
- Help the project team practise planning, collaboration, development, testing, and delivery.

### Intended users

| User | What they need |
|---|---|
| Visitor / Student | View fest details, browse events and schedules |
| Participant | Register for events and view registration details |
| Organizer / Admin | Manage events, registrations, and announcements |
| Project team | Plan tasks, track progress, review, and test the website |

---

## ✨ 2. Proposed Website Features

The following is a practical feature scope. Mark features as completed only after they have been implemented and tested.

### Student-facing website

- Home page with fest name, theme, dates, and highlights.
- About page describing the fest and organizing institution.
- Events page with event cards and categories.
- Event details page with description, rules, venue, date, and capacity.
- Schedule page showing event timings.
- Registration form for participants.
- Announcements / updates section.
- Contact page with organizer contact information.
- Responsive navigation and mobile-friendly layout.

### Organizer / admin features

- Admin login and protected dashboard.
- Add, edit, view, and delete events.
- View participant registrations.
- Search or filter registrations by event.
- Update event capacity and registration status.
- Publish or update announcements.

### Suggested MVP (first release)

Build these first so the project stays achievable:

1. Home page and navigation.
2. About page.
3. Events listing and event details.
4. Registration form.
5. Admin event management.
6. Registration list for organizers.
7. Responsive design and basic testing.

Authentication, email notifications, QR check-in, analytics, and payment integration can be considered future enhancements.

---

## 🧭 3. Project Planning: Tasks and Activities

Use this work breakdown structure to plan and track the project. Assign one owner and a target date to every task in your team's project tracker.

| Phase | Task / Activity | Expected output |
|---|---|---|
| Initiation | Identify the problem and project purpose | Project idea |
| Initiation | Identify stakeholders and intended users | Stakeholder list |
| Initiation | Define project objectives and success criteria | Project objectives |
| Initiation | Prepare project charter and scope | Approved project scope |
| Planning | Gather student and organizer requirements | Requirements list |
| Planning | Separate functional and non-functional requirements | SRS / requirement notes |
| Planning | Prioritize MVP features | Prioritized backlog |
| Planning | Estimate effort and set milestones | Project schedule |
| Planning | Assign roles and responsibilities | Responsibility matrix |
| Planning | Identify risks and responses | Risk register |
| Design | Create user flows and sitemap | Navigation plan |
| Design | Create wireframes and page layouts | Wireframes |
| Design | Decide colors, typography, and components | UI style guide |
| Design | Design database entities and relationships | Database design |
| Development | Set up GitHub repository and branches | Shared code repository |
| Development | Create frontend project structure | Frontend foundation |
| Development | Build home, about, and navigation pages | Public website pages |
| Development | Build events listing and event details | Events module |
| Development | Build registration form and validation | Registration module |
| Development | Set up backend and API routes | Backend foundation |
| Development | Connect MongoDB and create models | Database integration |
| Development | Build admin authentication | Protected admin access |
| Development | Build event management APIs | Event CRUD |
| Development | Build registration management APIs | Registration management |
| Integration | Connect frontend forms to backend APIs | End-to-end workflows |
| Testing | Test navigation and responsive layouts | UI test results |
| Testing | Test form validation and API responses | Functional test results |
| Testing | Test duplicate and invalid registrations | Edge-case results |
| Testing | Fix bugs and retest | Stable release candidate |
| Deployment | Prepare production environment variables | Deployment configuration |
| Deployment | Deploy frontend and backend | Live application |
| Deployment | Verify production database connection | Deployment validation |
| Closure | Prepare user guide and project report | Documentation |
| Closure | Demonstrate the project and collect feedback | Final demo and feedback |
| Closure | Review outcomes and lessons learned | Project closure notes |

### Suggested milestone plan

This is an example schedule for a small student team. Adjust it to your actual semester timeline.

| Week | Milestone | Main activities |
|---|---|---|
| 1 | Initiation and planning | Scope, requirements, roles, backlog |
| 2 | UI and database design | Sitemap, wireframes, schema |
| 3 | Frontend development | Home, about, events, schedule |
| 4 | Backend development | APIs, MongoDB models, admin access |
| 5 | Integration | Registration and admin workflows |
| 6 | Testing and release | Bug fixes, deployment, documentation |

### Team roles and responsibilities

A team member can take more than one role depending on team size.

| Role | Responsibilities |
|---|---|
| Project Lead | Scope, milestones, task allocation, meetings, progress tracking |
| UI/UX Designer | User flows, wireframes, visual consistency |
| Frontend Developer | Pages, components, responsive design, API integration |
| Backend Developer | APIs, validation, authentication, server logic |
| Database / QA Member | Schema, test cases, data checks, bug tracking |
| Documentation Lead | README, user guide, report, presentation |

### Project management activities

- Hold a short weekly progress meeting.
- Maintain a task board with **To Do**, **In Progress**, **Review**, and **Done** columns.
- Break large tasks into smaller, assignable work items.
- Record task owner, priority, due date, and status.
- Use GitHub Issues for bugs and feature requests.
- Use GitHub Projects, Jira, or Trello to track the backlog.
- Use a simple Gantt chart or MS Project to track milestones and dependencies.
- Review scope changes before adding new features.
- Keep meeting notes and record important decisions.

### Definition of Done

A task is complete when:

- The agreed requirement is implemented.
- The code has been reviewed by another team member where practical.
- The feature works on supported screen sizes.
- Validation and error states have been checked.
- No known critical bug remains.
- Relevant documentation has been updated.

---

## 🧱 4. Suggested Technology Stack

Use only the technologies that your team actually uses. The following is a suggested MERN implementation.

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | React | User interface |
| Styling | CSS / Tailwind CSS | Layout and responsive styling |
| Backend | Node.js | JavaScript runtime |
| API | Express.js | REST API and server routes |
| Database | MongoDB | Store events and registrations |
| ODM | Mongoose | MongoDB schema and model handling |
| Version control | Git and GitHub | Collaboration and source control |
| API testing | Postman | Test backend endpoints |
| Planning | GitHub Projects / Jira / Trello | Task and sprint tracking |
| Scheduling | MS Project / Gantt chart | Timeline and dependencies |

---

## 📁 5. Suggested Folder Structure

The following structure is a proposed MERN layout. It may differ from your current repository; adapt it to the code already created rather than moving files blindly.

```text
college-techfest-website/
│
├── client/                         # React frontend
│   ├── public/
│   │   └── images/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   │   ├── Navbar.jsx
│   │   │   ├── Footer.jsx
│   │   │   ├── EventCard.jsx
│   │   │   └── AnnouncementCard.jsx
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── About.jsx
│   │   │   ├── Events.jsx
│   │   │   ├── EventDetails.jsx
│   │   │   ├── Schedule.jsx
│   │   │   ├── Register.jsx
│   │   │   └── Contact.jsx
│   │   ├── admin/
│   │   │   ├── AdminLogin.jsx
│   │   │   └── AdminDashboard.jsx
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── styles/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
├── server/                         # Express backend
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   ├── eventController.js
│   │   └── registrationController.js
│   ├── middleware/
│   │   └── errorHandler.js
│   ├── models/
│   │   ├── Event.js
│   │   └── Registration.js
│   ├── routes/
│   │   ├── eventRoutes.js
│   │   └── registrationRoutes.js
│   ├── .env.example
│   ├── server.js
│   └── package.json
│
├── docs/
│   ├── requirements.md
│   ├── project-plan.md
│   └── test-cases.md
│
├── .gitignore
└── README.md
```

---

## 🗃️ 6. Database Design

For the suggested MongoDB implementation, start with two collections:

### Events collection

Stores information about each fest event.

| Field | Type | Description |
|---|---|---|
| title | String | Event name |
| slug | String | URL-friendly unique name |
| description | String | Event details |
| category | String | Coding, robotics, quiz, etc. |
| date | Date | Event date and time |
| venue | String | Event location |
| capacity | Number | Maximum participants |
| registrationOpen | Boolean | Whether registration is open |

### Registrations collection

Stores participant registration details.

| Field | Type | Description |
|---|---|---|
| event | ObjectId | Reference to an event |
| participantName | String | Student's name |
| email | String | Contact email |
| phone | String | Contact number |
| college | String | College name |
| teamName | String | Optional team name |
| status | String | Registered, cancelled, etc. |

### Relationship

One event can have many registrations. Each registration belongs to one event.

```text
Event (1) ─────────── (Many) Registration
```

### Example Mongoose model: `server/models/Event.js`

```javascript
const mongoose = require("mongoose");

const eventSchema = new mongoose.Schema(
  {
    title: {
      type: String,
      required: true,
      trim: true
    },
    slug: {
      type: String,
      required: true,
      unique: true,
      trim: true
    },
    description: {
      type: String,
      required: true
    },
    category: {
      type: String,
      required: true
    },
    date: {
      type: Date,
      required: true
    },
    venue: {
      type: String,
      required: true
    },
    capacity: {
      type: Number,
      required: true,
      min: 1
    },
    registrationOpen: {
      type: Boolean,
      default: true
    }
  },
  { timestamps: true }
);

module.exports = mongoose.model("Event", eventSchema);
```

### Example Mongoose model: `server/models/Registration.js`

```javascript
const mongoose = require("mongoose");

const registrationSchema = new mongoose.Schema(
  {
    event: {
      type: mongoose.Schema.Types.ObjectId,
      ref: "Event",
      required: true
    },
    participantName: {
      type: String,
      required: true,
      trim: true
    },
    email: {
      type: String,
      required: true,
      lowercase: true,
      trim: true
    },
    phone: {
      type: String,
      required: true,
      trim: true
    },
    college: {
      type: String,
      required: true,
      trim: true
    },
    teamName: {
      type: String,
      trim: true
    },
    status: {
      type: String,
      enum: ["registered", "cancelled"],
      default: "registered"
    }
  },
  { timestamps: true }
);

// Prevent the same email from registering twice for the same event.
registrationSchema.index(
  { event: 1, email: 1 },
  { unique: true }
);

module.exports = mongoose.model("Registration", registrationSchema);
```

### MongoDB connection: `server/config/db.js`

```javascript
const mongoose = require("mongoose");

async function connectDB() {
  try {
    await mongoose.connect(process.env.MONGO_URI);
    console.log("MongoDB connected successfully");
  } catch (error) {
    console.error("MongoDB connection failed:", error.message);
    process.exit(1);
  }
}

module.exports = connectDB;
```

### Backend entry point: `server/server.js`

```javascript
require("dotenv").config();

const express = require("express");
const cors = require("cors");
const connectDB = require("./config/db");

const app = express();

app.use(cors());
app.use(express.json());

app.get("/", (req, res) => {
  res.json({ message: "College TechFest API is running" });
});

// Add API routes here after creating them.
// app.use("/api/events", require("./routes/eventRoutes"));
// app.use("/api/registrations", require("./routes/registrationRoutes"));

const PORT = process.env.PORT || 5000;

connectDB().then(() => {
  app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
  });
});
```

### Environment variables: `server/.env.example`

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/college_techfest
```

Copy `.env.example` to `.env` for local development and add your own database connection string. **Never commit `.env` or real credentials to GitHub.**

---

## 🔌 7. Suggested API Endpoints

These are proposed endpoints for the backend. They will work only after the corresponding routes and controllers are implemented.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/events` | Get all events |
| GET | `/api/events/:id` | Get one event |
| POST | `/api/events` | Create an event (admin) |
| PUT | `/api/events/:id` | Update an event (admin) |
| DELETE | `/api/events/:id` | Delete an event (admin) |
| POST | `/api/registrations` | Register for an event |
| GET | `/api/registrations` | View registrations (admin) |
| GET | `/api/registrations/:id` | View one registration (admin) |
| PATCH | `/api/registrations/:id` | Update registration status (admin) |

Protect organizer endpoints with authentication and authorization before using them in a public deployment.

---

## 🧪 8. Testing Checklist

- [ ] Home page and navigation links open correctly.
- [ ] Events display the correct information.
- [ ] Event details show date, venue, rules, and capacity.
- [ ] Required registration fields cannot be left empty.
- [ ] Invalid email and phone values are rejected.
- [ ] A participant cannot register twice for the same event.
- [ ] Registration is blocked when an event is closed or full.
- [ ] Admin-only actions cannot be accessed by ordinary visitors.
- [ ] Website layout works on mobile, tablet, and desktop.
- [ ] API errors are handled without crashing the application.
- [ ] Production environment variables are configured securely.

---

## ▶️ 9. Getting Started

The commands below assume a MERN implementation. Adjust them if your project uses a different setup.

### Prerequisites

- Node.js and npm
- MongoDB local installation or MongoDB Atlas account
- Git

### Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/college-techfest-website.git
cd college-techfest-website
```

### Install backend dependencies

```bash
cd server
npm install
```

Create a `.env` file using `.env.example` as a reference, then configure `MONGO_URI`.

### Start the backend

```bash
npm run dev
```

Add a `dev` script such as `"dev": "nodemon server.js"` to `server/package.json` if you use Nodemon.

### Install and start the frontend

Open another terminal:

```bash
cd client
npm install
npm run dev
```

The frontend and backend must both be configured and running for the complete application to work.

---

## 🔐 10. Security and Good Practices

- Keep database credentials and secrets in environment variables.
- Validate and sanitize data on the backend, not only in the browser.
- Protect admin routes with authentication and role checks.
- Use HTTPS in production.
- Avoid storing passwords in plain text; hash them with a suitable password-hashing library if authentication is implemented.
- Add rate limiting to public registration endpoints before production use.
- Do not expose private participant information publicly.
- Use meaningful Git commits and review changes before merging.

---

## 🌱 11. Future Enhancements

- Email confirmation after successful registration.
- QR-code based participant check-in.
- Team registration for group events.
- Waitlist when an event reaches capacity.
- Admin analytics for registrations and event participation.
- Downloadable participant lists.
- Search, category filters, and event reminders.
- Integration with a college identity or student portal.

---

## 👨‍💻 12. Collaboration Workflow

1. Clone the repository.
2. Create a separate branch for each feature or bug fix.
3. Make small, meaningful commits.
4. Push the branch to GitHub.
5. Open a Pull Request and request a team review.
6. Test the changes before merging into `main`.
7. Keep the project board and README updated.

Example:

```bash
git checkout -b feature/events-page
git add .
git commit -m "Add events listing page"
git push origin feature/events-page
```

---

## 📄 13. Project Outcome

The expected outcome is a responsive and maintainable college fest website that makes event information easier to access and helps organizers manage registrations more efficiently. The project also gives team members practical experience in requirement analysis, project scheduling, UI/UX design, database modelling, API development, version control, testing, and teamwork.

## 🙌 Acknowledgement

Developed as a collaborative academic project. Thanks to all team members, faculty mentors, and contributors who support the planning and development of the College TechFest Website.

---

**Made with teamwork and a passion for technology. 🚀**
