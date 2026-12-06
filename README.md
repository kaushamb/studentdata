# Student Data — React

A React app with a login page and an admin view that fetches student records from an API, shows each student's marks and totals, and opens a detail page per student.

![React](https://img.shields.io/badge/React-16-61DAFB?logo=react&logoColor=white) ![React Router](https://img.shields.io/badge/React_Router-5-CA4245?logo=reactrouter&logoColor=white) ![Bootstrap](https://img.shields.io/badge/Bootstrap-4-7952B3?logo=bootstrap&logoColor=white)

## Features

- **Login and logout** routes guarding the admin area.
- **Admin dashboard** that fetches student data from a JSON API and renders it in a list.
- **Marks totals** calculated for each student.
- **Detail page** for an individual student.
- Client-side routing with React Router (`/`, `/admin`, `/detail`, `/logout`).

> Note: the original demo data was hosted on myjson.com, which has since shut down. Point the fetch URL in `src/components/admin.js` at your own JSON endpoint to run it.

## Tech stack

React 16 · React Router 5 · Bootstrap 4 · Fetch API · Create React App

## Getting started

```bash
npm install
npm start
```

Open http://localhost:3000.

---

Built by [Kaushamb Tiwari](https://github.com/kaushamb) · [LinkedIn](https://www.linkedin.com/in/kaushamb-tiwari-167004129/)
