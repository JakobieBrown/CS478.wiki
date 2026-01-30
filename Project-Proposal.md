# Background
Online multiplayer games rely on matchmaking systems, isolated game sessions, and real-time synchronization to coordinate competitive play between users. This project investigates how these concepts can be applied within a small-scale web application to better understand real-time, server-authoritative systems.
# Objectives
* Provide web-based user interface
* Provide authenticated user access
* Implement simple FCFS-based matchmaking
* Create authoritative game sessions
* Support server-controlled game state simulation and synchronization
# Scope
This project will consist of an ASP.NET Core MVC web application hosting a small collection of simple two-player games. Users select a game, enter a waiting queue, and are matched with another user using an FCFS strategy. Upon a successful match, both users are placed into an isolated game session. The server maintains authoritative control over the game state and periodically sends state updates to connected clients.
Advanced features such as ranking systems, skill-based matchmaking, spectators, and anti-cheat mechanisms are outside the scope of this project.
# Technologies
* ASP.NET Core MVC framework
* Microsoft SQL Server
* C#
* HTML
* CSS
* JavaScript
# Feasibility
## Technical
The development team possesses prior experience in both game design and web application development, including hands-on work with ASP.NET Core through coursework in Advanced Programming and internship experience.
Team members will be on different machines utilizing Windows as their operating system and Microsoft Visual Studio as their IDE.
## Scope 
The scope of the project is intentionally constrained to exclude advanced features, allowing focus on core systems to increase the likelihood of successful completion within the available timeframe.
# Risks
## Learning Curve
The project involves the design and implementation of internet-based synchronization systems, an area in which the development team has limited prior experience.
## Hosting
The project is a web-based application that ideally requires deployment to a publicly accessible web server with appropriate DNS configuration. Testing in an internet-accessible environment is preferred; however, hosting solutions may introduce additional costs. Potential low-cost or no-cost hosting options are currently being explored

