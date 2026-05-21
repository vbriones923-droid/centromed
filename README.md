# Login Portal & Task Management System

A simple web-based login portal and task management dashboard for administrators and employees.

## Features

- Admin login
- Create user accounts
- Edit user credentials
- Suspend or activate accounts
- Remove users
- Assign tasks to employees
- Set deadline and priority
- User task dashboard
- Update task status: Pending, Working, Accomplished
- Deadline alerts
- Overdue alerts
- Print report
- Mobile responsive layout

## Default Admin Login

Username: `admin`  
Password: `admin123`

## How to Publish on GitHub Pages

1. Create a new repository on GitHub.
2. Upload all files from this folder.
3. Go to **Settings**.
4. Go to **Pages**.
5. Under **Build and deployment**, choose:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
6. Click **Save**.
7. Wait for GitHub Pages to generate your live website link.

## Important Note

This version uses browser `localStorage`, meaning data is saved only on the device/browser being used.

For a real company/organization system with shared online database, add a backend such as:
- Firebase
- Supabase
- Laravel + MySQL
- Node.js + MongoDB
