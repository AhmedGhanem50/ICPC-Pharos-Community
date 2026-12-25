# ICPC Pharos Community

> **Archived.** This was a university project from 2024. The idea moves to [SolvingSphere](https://github.com/KhaledGhonem724/SolvingSphere), a site to solve and judge problems, which gets communities, training, teams and contests of its own. New work happens there.

A website for the ICPC community of Pharos University: coaches publish trainings with problems from Codeforces and LeetCode, and students enroll and follow them.

## What it does

- Sign up and log in, with a university number and Codeforces and LeetCode handles
- Trainings with their topics and problems
- A cart to choose trainings and enroll in them
- Profiles for students and for admins
- An admin page to add trainings and see who enrolled

## How it is made

PHP without a framework, MySQL, HTML and CSS. Each page has a model, a view and a controller in `includes/`.

## What each part becomes in SolvingSphere

| Here | There |
| --- | --- |
| The site of one community | Any number of communities, each with a public page |
| `isadmin` | Owner, admin, coach and member |
| Trainings and topics | Trainings with levels and weeks, attendance, and a page that shows the coach who is behind |
| Problems as links | Problems that are solved and judged on the site |
| Enrolling with a cart | Requests to join, which the coach accepts |
| Handles in the profile | Teams, contests with a live scoreboard, and rankings |

## Please do not put this version online

It is kept to show where the project started. It has known security problems, and nobody will fix them here.
