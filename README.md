# Meal Management System

A cloud-based, multi-tenant web application for managing shared meals, expenses, and deposits in a mess, hostel, dormitory, or any group that splits food costs. Built to replace error-prone, single-user Excel spreadsheets with a structured, role-aware, real-time platform.

Table of Contents

Overview
Problem It Solves
Features
Tech Stack
Architecture
User Roles & Permissions
Core Business Logic
Getting Started
Environment Variables
Project Structure
API Build Order
Database Schema
Scripts
Testing
Git Strategy
Deployment
Roadmap
Contributing
License

Overview

Meal management for shared households, mess groups, and dormitories is usually handled through spreadsheets — hard to use on mobile, editable by only one person at a time, error-prone, and with no history, authentication, or notifications.

The Meal Management System replaces that with a proper multi-user web app where every member has an individual account, meals and expenses are logged in real time, financial calculations are automated, and monthly/weekly reports are generated and exportable.

Target users: bachelor mess, hostel, student dormitory, family household, office food management — any group that pools money and tracks shared meals.

Problem It Solves

Spreadsheet-based trackingThis systemHard to use on mobileFully responsive web appOnly one editor at a timeReal-time, multi-userManual, breakable formulasAutomated, tested calculationsNo authenticationJWT auth + role-based accessNo audit trailEvery key action loggedNo alertsLow-balance, month-close, and new-expense notificationsManual monthly reportsOne-click generate & export (PDF/Excel/CSV)

Features

🔐 JWT authentication with refresh tokens, email verification, and password reset
👥 Role-based access control — Owner, Manager, Member
🏠 Create/join a mess via invite code or shareable link
🍽 Daily meal logging (own meals, or on behalf of any member)
💵 Expense tracking with receipt image upload (Cloudinary)
💰 Deposit tracking with full per-member history
📊 Automatic meal-rate, meal-cost, balance, and cash-in-hand calculations
📅 Month close/reopen workflow with historical data locking and audit logging
📈 Dashboard with summary cards, trend charts, and top-spender/most-meals highlights
📄 Monthly, weekly, per-member, and category-based reports — exportable as PDF, Excel, and CSV
🔔 Real-time notifications (low balance, month closing soon, new expense)
🌗 Dark mode, and English/Bangla language support
🧾 Full activity log for auditability
📱 Responsive UI, usable on both mobile and desktop

See docs/SRS.md (or your SRS document) for the complete, numbered functional requirements.

Tech Stack

LayerTechnologyFrontendNext.js, TanStack Query, AxiosBackendNestJS, TypeScriptORMPrismaDatabasePostgreSQLMedia StorageCloudinary (receipts, avatars)AuthJWT (access + refresh tokens)API DocsSwagger

Architecture

┌─────────────┐ HTTPS ┌──────────────┐ Prisma ┌──────────────┐
│ Next.js │ ───────────────▶ │ NestJS API │ ─────────────────▶ │ PostgreSQL │
│ Frontend │ ◀─────────────── │ (REST + JWT) │ ◀───────────────── │ Database │
└─────────────┘ └──────┬───────┘ └──────────────┘
│
▼
┌─────────────┐
│ Cloudinary │
│ (media store) │
└─────────────┘

The backend is organized into isolated NestJS modules (Auth, User, Mess, Member, Meal, Expense, Deposit, Dashboard, Report, Notification), each following a consistent Controller → Service → DTO → Entity → Module structure.

User Roles & Permissions

Access is scoped per mess — a single account can hold different roles in different messes.

CapabilityOwnerManagerMemberCreate a mess✅❌❌Assign / revoke Manager role✅❌❌Invite / remove members✅❌❌Delete mess / transfer ownership✅❌❌Add / edit meals (own)✅✅✅Add / edit meals (others)✅✅❌Add deposits✅✅Own onlyAdd / edit expenses✅✅❌Close / reopen the month✅❌❌Manage mess settings✅❌❌View reports & balance✅✅Own + summary

Core Business Logic

These calculations are the heart of the system and are covered by dedicated unit tests.

Meal Rate = Total Mess Expense ÷ Weighted Total Meals
Member Meal Cost = Member's Weighted Meal Count × Meal Rate
Member Balance = Member's Total Deposit − Member's Meal Cost
Cash in Hand = Total Deposits − Total Expenses

At month close, the system snapshots total expense, total meals, meal rate, and every member's cost/balance into the database — so historical reports stay accurate even if the calculation logic changes later.

Getting Started

Prerequisites

Node.js ≥ 18
PostgreSQL ≥ 14
A Cloudinary account (for receipt/avatar uploads)
npm or pnpm

Installation

bash# Clone the repository
git clone https://github.com/<your-username>/meal-management-system.git
cd meal-management-system

# Install backend dependencies

cd backend
npm install

# Install frontend dependencies

cd ../frontend
npm install

Database Setup

bashcd backend
cp .env.example .env # fill in your DATABASE_URL and secrets
npx prisma migrate dev
npx prisma db seed # optional: seed demo data

Run Locally

bash# Backend (from /backend)
npm run start:dev # runs on http://localhost:4000

# Frontend (from /frontend)

npm run dev # runs on http://localhost:3000

Swagger API docs are available at http://localhost:4000/api/docs once the backend is running.

Environment Variables

Backend (backend/.env)

envDATABASE_URL=postgresql://user:password@localhost:5432/meal_management
JWT_ACCESS_SECRET=your_access_secret
JWT_REFRESH_SECRET=your_refresh_secret
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
MAIL_HOST=smtp.example.com
MAIL_USER=your_mail_user
MAIL_PASS=your_mail_pass
PORT=4000

Frontend (frontend/.env.local)

envNEXT_PUBLIC_API_BASE_URL=http://localhost:4000

Project Structure

Backend

backend/
├── src/
│ ├── auth/
│ ├── users/
│ ├── mess/
│ ├── members/
│ ├── meals/
│ ├── expenses/
│ ├── deposits/
│ ├── reports/
│ ├── dashboard/
│ ├── notifications/
│ ├── common/
│ ├── prisma/
│ ├── config/
│ ├── guards/
│ └── decorators/
└── prisma/
└── schema.prisma

Frontend

frontend/
├── app/
├── components/
├── hooks/
├── services/
├── types/
├── store/
├── utils/
├── constants/
├── lib/
└── features/

API Build Order

APIs are implemented in a fixed sequence, since later modules depend on earlier ones:

Auth → User → Mess → Member → Meal → Expense → Deposit → Dashboard → Report → Notification

Database Schema

The full entity-relationship model — users, messes, members, invitations, months, weekly_summaries, meals, deposits, expense_categories, expenses, member_month_summary, notifications, activity_logs, refresh_tokens, and auth_tokens — is defined in prisma/schema.prisma and documented in the class/ER diagrams under docs/diagrams.

Run npx prisma studio from /backend to browse the database visually during development.

Scripts

CommandLocationDescriptionnpm run start:devbackendStart API in watch modenpm run buildbackendBuild for productionnpm run testbackendRun unit testsnpm run test:e2ebackendRun end-to-end testsnpx prisma migrate devbackendRun database migrationsnpx prisma studiobackendOpen Prisma Studionpm run devfrontendStart frontend dev servernpm run buildfrontendBuild frontend for production

Testing

Every backend module has automated tests covering create, update, delete, input validation, and role-based authorization. Core business-logic calculations (meal rate, member cost, balance, cash in hand) have dedicated unit tests, since they're the system's most important — and most breakable — logic.

bashcd backend
npm run test # unit tests
npm run test:e2e # integration tests
npm run test:cov # coverage report

Git Strategy

No direct commits to main.
Branches: main, develop, and feature branches (feature/auth, feature/meals, feature/expenses, feature/report, …).
Commit messages follow Conventional Commits:

feat(auth): implement JWT login
feat(meals): add meal CRUD
fix(report): correct meal rate calculation
refactor(expense): optimize queries

Deployment

ComponentPlatformFrontendVercelBackend APIRailwayDatabaseNeon (PostgreSQL)Media StorageCloudinary

Each environment is configured entirely through environment variables — no hardcoded secrets or URLs.

Roadmap

QR code invites
Progressive Web App (PWA) shell
Email notifications (in addition to in-app)
Backup & restore
Third-party SSO

Contributing

Fork the repository
Create a feature branch (git checkout -b feature/your-feature)
Commit using Conventional Commits
Push and open a Pull Request against develop

License

This project is licensed under the MIT License.

<p align="center">Built as a full-stack learning & personal project.</p>
