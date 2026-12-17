# University Event Management Website (ASP.NET Web Forms + SQL Server)

A web portal for running a university event or competition. Students register teams for events, sponsors choose packages, and admins manage events, mentors, the student executive team, feedback and reports. It's built with **ASP.NET Web Forms (C#)** on a **SQL Server** database.

## Features

**For participants**
- Sign up, log in (session-based) and edit your profile
- Browse upcoming events with price and team-size limits
- **Register a team** for an event, then update the team or manage its members
- Submit event feedback

**For sponsors**
- Choose a sponsorship package

**For admins**
- Admin dashboard
- Add and delete events
- Manage faculty mentors and the student executive team
- View and manage all registered teams
- Generate reports

## Pages

| Area | Pages |
|---|---|
| Auth and profile | `Signup`, `Login`, `EditProfile` |
| Participants | `UserDashboard`, `Students` (upcoming events), `RegisterTeam`, `UpdateTeam`, `ManageTeams`, `Feedback` |
| Sponsors | `SponserPackageSelection` |
| Admin | `Admin`, `AdminDashboard`, `AddEvent`, `DeleteEvent`, `FacultyMentorManagement`, `StudentExecutiveManagement`, `GenerateReport` |

Each page is an `.aspx` markup file with a matching `.aspx.cs` code-behind. Data access uses ADO.NET (`SqlConnection` / `SqlCommand`) with parameterized queries against tables such as `User`, `Events`, `Team`, `TeamMembers`, `StudentExecutives`, `Feedback` and `Sponsors`.

## Running it

1. In Visual Studio, create an **ASP.NET Empty Web Site** and add these files to it.
2. Create a SQL Server database named `SE` with the tables above.
3. Update the connection string in the code-behind files. It currently points at a local development machine (`Data Source=DESKTOP-EO0CMVG;Initial Catalog=SE;Integrated Security=True`); moving it into `Web.config` would be the cleaner fix.
4. Press F5 to run.

---
University Software Engineering course project.
