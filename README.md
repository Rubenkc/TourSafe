# TourSafe

TourSafe is a full-stack web application that allows users to report traffic violations and track incidents in their area. Administrators can review and manage reports through a moderation system.

## Live Demo

https://incident-tracker-1-hw2x.onrender.com/

## Features

- User authentication using JWT
- Create, update, and delete traffic incident reports
- Admin moderation system (approve / decline reports)
- Status-based filtering (pending, approved, declined)
- Responsive UI for mobile and desktop
- Color-coded community map based on their percentage of citywide crime

## Tech Stack

- Frontend: React
- Backend: Node.js, Express
- Database: PostgreSQL
- Authentication: JWT

## Overview

TourSafe is a full-stack application with a clear data flow between its frontend, backend, and database. It includes user authentication, protected routes, and an administrative workflow for managing user-generated data. The application also integrates Chicago crime data into a map that visualizes crime distribution across the city’s 77 community areas.

## Planned Improvements

- Automatically refresh crime data on a scheduled interval
- Maintain a rolling one-year crime dataset

## Getting Started

1. Clone the repository
2. Install dependencies
3. Set up environment variables
4. Run the server and client
