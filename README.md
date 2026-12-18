# TicketOps
A personal IT helpdesk ticketing system built with Python, Flask, HTML/CSS and AI, for practicing creating, managing and resolving support tickets.


Helpdesk: AI-assisted IT ticketing system

Helpdesk is a web-based ticketing system I'm building to practice real-world IT support workflows. I create tickets as pretend employees at a fake company, then work them as the technician, taking each one from New to In Progress, On Hold, Resolved and Closed.

The app is built with Python and Flask, uses a SQLite database to store tickets and users, and has a custom HTML/CSS interface modeled on enterprise tools like ServiceNow. An AI assistant (run locally with Ollama) suggests a category and priority for new tickets, recommends troubleshooting steps, and drafts resolution notes.

Features

Create, view, update and close tickets
Ticket lifecycle with priorities, categories and work notes
Dashboard showing open tickets by state
AI suggestions for triage and resolution notes
Planned: user login with hashed passwords and role-based access

Built with: Python, Flask, SQLite, SQLAlchemy, Jinja, HTML/CSS, HTMX, Ollama

Why I built it: to get hands-on practice with IT service management, web development, and applying AI to support work, alongside my CIT studies and IT certification goals.