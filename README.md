**📘 GitHub Simulation Console Application
Semester Project – Data Structures (C++)**

This project is a console-based simulation of GitHub, developed using C++ and implemented with Data Structures such as Hash Tables, Trees, Linked Lists, and Graphs.
It allows users to create accounts, manage repositories, make commits, follow other users, and perform operations similar to GitHub — all through a text-based interface.

This project follows OOP principles, 3-file structure, CSV-based persistent storage, and Git version control workflow.

🎯 Project Objectives

Apply data structures effectively in a real-world simulation.

Build a C++ console application mimicking GitHub functionalities.

Learn and utilize Git/GitHub for version control.

Strengthen problem-solving and programming skills.

Store user data in CSV files and load them at runtime.

🧭 Features Overview
1. User Accounts (Hash Table)

✔ Register with unique username & password

✔ Login & Logout

✔ View your own or others’ profiles

✔ Profiles display:

Username

Followers

Repositories

Files inside public repositories

2. Repositories (Trees + Linked Lists)

✔ Create new repositories

✔ Delete repositories

✔ Make repository public/private

✔ Fork public repositories

✔ View repository statistics (files, commits, fork count)

Files in Repositories (Linked List)

✔ Add files

✔ Delete files

Commits (Linked List)

✔ Add commits (stored chronologically; newest at head)

3. Social Features (Graph)

✔ Follow/unfollow any user

✔ Graph maintains edges representing follow relationships

4. Persistent Storage

All actions automatically update CSV files:

users.csv

repos.csv

commits.csv

files.csv

followers.csv

The program loads all CSV data at startup.

🏗 Data Structures Used
🔹 Hash Table – User Management

Used for:

Registering users

Login validation

Fast profile lookup

Provides O(1) average lookup time.

🔹 Tree – Repository Index

Each user’s repositories are stored in a Binary Search Tree:

Fast search (O(log n))

Nodes represent repositories

🔹 Linked Lists – Commits & Files

Each repository has:

A linked list of commits

A linked list of files

Linked lists allow:

Fast insertion (at head)

Chronological commit order

🔹 Graph – Social Network

Users = Nodes

Follow relationships = Edges

Supports:

Follow

Unfollow

Display followers
