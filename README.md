# 🏆 Sports Betting App

A full-stack web application developed to simulate a sports betting platform. The project allows users to view matches and teams, create custom tickets with multiple sports events, and manage their betting portfolio.

## 💻 Technologies Used

### Backend (API)
* **Language:** C#
* **Framework:** .NET 8 (ASP.NET Core Web API)
* **ORM:** Entity Framework Core
* **Database:** SQLite (`betting.db`)

### Frontend (Client)
* **Package Manager:** npm
* *(Add your specific frontend technology here, e.g., Angular, React, Vue, HTML/CSS/JS)*

## 🚀 Local Setup Instructions

To run this project locally, follow these steps:

### 1. Clone the repository
git clone https://github.com/your-username/SportsBettingApp.git
cd SportsBettingApp

### 2. Start the Backend
Ensure you have the .NET 8 SDK installed. Open the terminal in the backend folder:

cd Backend\BettingApp.API

# Install the Entity Framework tool (if not already installed globally)
dotnet tool install --global dotnet-ef

# Apply database migrations to the SQLite database
dotnet ef database update

# Run the application
dotnet run

The API will be available at http://localhost:xxxx (the exact port will be displayed in the terminal).

### 3. Start the Frontend
Open a new terminal in the client folder:

cd BettingApp-Client

# Install dependencies
npm install

# Start the client application
npm start
