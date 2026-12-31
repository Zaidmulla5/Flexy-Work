# Flexy Work: Student & Employee Work Platform

**Flexy Work** is a web platform connecting students and working professionals with short-term and daily technical tasks. It focuses on clear user flows for browsing opportunities, filtering by skills and duration, and matching candidates with suitable tasks.

## Key Features
- **Opportunity Discovery:** Browse short-term and daily technical tasks filtered by skill tag (`Python`, `SQL`, `Flutter`, `Web Dev`, `Data Entry`).
- **Smart Task Matching (`matcher.py`):** Python matching engine that scores and recommends tasks to users based on skill overlap and availability.
- **Structured Database Schema (`schema.sql`):** Relational model covering users, tasks, and applications.
- **Interactive Platform Prototype (`index.html`):** Clean web interface for browsing tasks, filtering by category, and posting new short-term gigs.

## Tech Stack
- **Frontend:** HTML5, CSS3, JavaScript
- **Backend / Matching Logic:** Python 3
- **Database Design:** SQL

## Project Structure
- `index.html` — Responsive web platform prototype for browsing, filtering, and posting short-term technical work.
- `matcher.py` — Skill-based task matching engine for pairing students/employees with suitable tasks.
- `schema.sql` — SQL schema for users, tasks, and task applications.

## Quick Start
```bash
python3 matcher.py
```
Or open `index.html` directly in a browser to explore the platform UI.
