# Code Editor Backend by Zlaam

This project provides the backend functionality for a code editor, built using TypeScript, Express, and Drizzle ORM. It handles tasks such as user authentication, file uploads, database migrations, and provides RESTful APIs for the frontend.

## Features
- Full-stack backend to manage features of a code editor application.
- Database migrations, seeding, and reset functionality using Drizzle ORM.
- Linting, formatting, and type-checking for code quality.
- Support for file uploads and media management via Cloudinary.
- Authentication using JWT and bcrypt for password hashing.
- Real-time logging and error tracking with Winston.
- Pre-configured Git hooks using Husky for commit linting and pre-commit checks.

## Technologies Used
- **Node.js**: Backend runtime environment
- **Express.js**: Web framework
- **TypeScript**: For static type checking and development
- **Drizzle ORM**: For interacting with the database
- **bcrypt**: Password hashing
- **cloudinary**: For image and media storage
- **dotenv-flow**: For managing environment variables
- **concurrently**: For running multiple commands simultaneously
- **prettier**: Code formatting
- **eslint**: Linting
- **husky**: Git hooks
- **commitlint**: Ensures proper commit message format
- **winston**: Logging

## Setup & Installation

### 1. Clone the Repository
First, clone the repository to your local machine:
```bash
git clone https://github.com/yourusername/code-editor-backend-by-zlaam.git
cd code-editor-backend-by-zlaam

2. Install Dependencies
Install the necessary dependencies using bun (make sure you have bun installed):

bun install
3. Environment Setup
Create a .env file in the root directory and add the required environment variables for the application (e.g., database credentials, API keys for Cloudinary, JWT secrets). You can check the example .env.example file for variable names.

4. Install Husky
Husky is used for Git hooks to lint your commits. After installation, Husky will automatically be set up.

bun run prepare
5. Build & Start the Application
Development Mode
To run the application in development mode:

bun run dev
This will start the development server with hot-reloading.

Production Mode
To build and run the application in production mode:

bun run prestart  # This will build the project and copy necessary files
bun run start     # This starts the server in production
Available Scripts
lint
Runs the linting tools on the codebase (ESLint and Prettier):

bun run lint
type-check
Runs TypeScript's type checking without emitting files:

bun run type-check
build
Builds the project using TypeScript:

bun run build
dev
Runs the project in development mode with automatic reloading:

bun run dev
prebuild
Cleans the dist folder and runs lint checks before building:

bun run prebuild
start
Starts the project in production mode after building:

bun run start
db:makemigrations
Generates new database migration files:

bun run db:makemigrations
db:migrate
Applies the database migrations:

bun run db:migrate
db:seed
Seeds the database with initial data:


bun run db:seed
db:push
Pushes the schema to the database:

bun run db:push
db:rollback
Rolls back the last database migration:

bun run db:rollback
db:studio
Opens Drizzle ORM's studio to interact with the database:

bun run db:studio
Git Hooks with Husky
Pre-commit: Runs linting checks before each commit.

Pre-push: Ensures linting checks are passed before pushing to remote.

If you need to bypass these hooks (e.g., in CI/CD), use the following:

git commit --no-verify

### Key Sections:
- **Installation**: How to set up the project, including dependency installation and environment setup.
- **Scripts**: Details on running linting, building, and starting the application.
- **Database Management**: Instructions for running migrations and seeding the database.
- **Git Hooks**: Explanation of Husky for pre-commit and pre-push checks.

Make sure to replace `yourusername` with your actual GitHub username in the `git clone` URL and update any relevant environment variables for your setup. This `README.md` provides everything needed for a developer to set up and contribute to the project.
