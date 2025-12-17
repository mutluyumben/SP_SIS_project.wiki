# 📊 Week 1 Project Status Report (12/12 - 19/12/2025)

* Organizational setup completed (Repo, Branch Rules, Milestones).
* Initial documentation (README, etc.) added.
* Team started working on individual tasks (Issues).

Major Completed Tasks
* Pull Request requirement implemented for “develop” and “main” branches.
* Project dashboard and Milestones created.

* Management goals achieved 100%.
* Code activity goals will be reviewed after members' first PRs are merged.

## Objective
To plan the Docker and DevOps infrastructure of the project and to establish a foundation for the system architecture and automation processes.

## Docker System Architecture Plan
The project is designed to run via two main containers:

### 1. PostgreSQL Database Container
- *Purpose:* To store student information.
- *Persistence:* Data persistence will be ensured using Docker Volumes to prevent data loss.
- *Configuration:* Will be managed via POSTGRES\_DB, POSTGRES\_USER, and POSTGRES\_PASSWORD environment variables.
- *Image Name:* \[sefa ercanli]/sis-project-postgres

### 2. C++ Application Container
- *Purpose:* To run the Student Information System application.
- *Network:* Will connect to the PostgreSQL container via a Docker Network.
- *Image Name:* \[sefa ercanli]/sis-project-app

## CI/CD (GitHub Actions) Research
- Research was conducted on compiling C++ projects using GitHub Actions.
- *Planned Workflow:*
  1. Checkout code
  2. Build
  3. Test (In upcoming weeks)
- The goal is to automate the building of Docker images.