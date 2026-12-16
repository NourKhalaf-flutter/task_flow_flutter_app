# Task Flow

A task management app that helps users organize their daily work and track their progress through a simple interface and a practical user experience.

## Features

- **Sign up & sign in**: create a new account and sign in with email and password or with a Google account.
- **Account verification**: verify your email with an activation code sent to you.
- **Category management**: use the built-in general categories, or create custom ones with your own name, icon, and color.
- **Task management**: add and edit tasks and organize them under the right category.
- **Task scheduling**: set dates for your tasks to plan and follow up on your work.

## 📸 Screenshots

<p align="center">
  <img src="assets/screenshots/login.png" width="250"/>
    &emsp;&emsp;
  <img src="assets/screenshots/sign_up.png" width="250"/>
    &emsp;&emsp;
  <img src="assets/screenshots/reset_password.png" width="250"/>
</p>

<p align="center">
  <img src="assets/screenshots/home.png" width="250"/>
    &emsp;&emsp;
  <img src="assets/screenshots/profile.png" width="250"/>
    &emsp;&emsp;
  <img src="assets/screenshots/categories_list.png" width="250"/>
</p>

<p align="center">
  <img src="assets/screenshots/add_task.png" width="250"/>
    &emsp;&emsp;
  <img src="assets/screenshots/schedule.png" width="250"/>
    &emsp;&emsp;
  <img src="assets/screenshots/add_category.png" width="250"/>
</p>
 

## Tech Stack

| Area | Technology |
|------|------------|
| Framework | Flutter, Dart |
| Authentication | Firebase Authentication, Google Sign-In |
| Database | Cloud Firestore |
| State management | Provider |
| Dependency injection | GetIt |
| Architecture | Clean Architecture |
| Version control | Git, GitHub |

## Architecture

The project follows **Clean Architecture**, separating the code into layers so it stays testable and easy to maintain:

```
lib/
├── core/            # Shared utilities, constants, DI setup
├── data/            # Data sources, models, repository implementations
├── domain/          # Entities, repository contracts, use cases
└── presentation/    # Screens, widgets, providers
```

<!-- TODO: adjust the folder names above to match your actual lib/ structure -->


## 👩‍💻 Author

**Nour Khalaf**

* GitHub: https://github.com/NourKhalaf-flutter

---

## 📄 License

This project is for educational and portfolio purposes.
