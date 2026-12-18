# Registration Screen

A Flutter app with **Registration** and **Login** screens, built around a reusable form controller, inline validation and a small set of shared widgets. It shows how to organize form logic outside the UI using `ChangeNotifier`, and how to rebuild only the parts of a form that change with `ListenableBuilder`.

> **Note:** This is a UI and form-logic demo. There is no backend: "Login successful" and "Account created" are shown as snackbars after the form validates. Nothing is sent to a server or saved to the device.

## Table of contents

- [Registration Screen](#registration-screen)
  - [Table of contents](#table-of-contents)
  - [Features](#features)
  - [Screens](#screens)
    - [Registration screen (home screen)](#registration-screen-home-screen)
    - [Login screen](#login-screen)
  - [Validation rules](#validation-rules)
  - [Project structure](#project-structure)
  - [How it works](#how-it-works)
    - [The controller](#the-controller)
    - [Rebuilding only what changed](#rebuilding-only-what-changed)
    - [Where logic lives](#where-logic-lives)
    - [Reusable widgets](#reusable-widgets)
  - [Theming](#theming)
  - [Getting started](#getting-started)
    - [Prerequisites](#prerequisites)
    - [Run the app](#run-the-app)

## Features

- Registration form with full name, email, phone, password, confirm password, gender and Terms & Conditions
- Login form with email, password, "Remember me" and "Forgot Password?"
- Inline validation with error messages that appear as the user interacts with each field
- Show/hide toggle for password fields
- Terms & Conditions must be accepted before registering
- Navigation between the two screens
- Reusable widgets for text fields and the logo
- One central Material 3 theme (colors, inputs, buttons, checkboxes, snackbars)
- Scrollable, width-limited layout that works on phones and wide screens, and stays usable when the keyboard is open

## Screens

### Registration screen (home screen)

The app opens here. Fields, in order:

| Field | Type | Notes |
|---|---|---|
| Full Name | Text | Required, minimum 3 characters |
| Email | Email keyboard | Required, must match an email pattern |
| Phone Number | Phone keyboard | Required, digits only, 7 to 15 digits |
| Password | Obscured text | Required, minimum 8 characters, show/hide icon |
| Confirm Password | Obscured text | Must match the password, show/hide icon |
| Gender | Dropdown | Male, Female or Other; required |
| Terms & Conditions | Checkbox | Must be checked to register |

Pressing **Register** hides the keyboard and validates all fields. If a field is invalid, the errors show inline and nothing else happens. If the form is valid but the terms are not accepted, a snackbar asks the user to accept them. Otherwise a snackbar confirms "Account created for *name*!". A **Login** link at the bottom opens the login screen.

### Login screen

| Field | Type | Notes |
|---|---|---|
| Email | Email keyboard | Same validation as registration |
| Password | Obscured text | Required, minimum 8 characters, show/hide icon |
| Remember me | Checkbox | Its state is shown in the success message |
| Forgot Password? | Button | Shows a demo "reset link sent" snackbar |

Pressing **Login** validates the form and shows a success snackbar. A **Sign Up** link opens the registration screen.

## Validation rules

All validators live in `Controller` (`lib/controllers/controller.dart`), not in the UI.

| Validator | Rule | Error message |
|---|---|---|
| `validateName` | Not empty, at least 3 characters (after trimming) | "Full name is required" / "Name must be at least 3 characters" |
| `validateEmail` | Not empty, matches `^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$` | "Email is required" / "Enter a valid email address" |
| `validatePhone` | Not empty, matches `^\d{7,15}$` (digits only) | "Phone number is required" / "Enter a valid phone number (7-15 digits)" |
| `validatePassword` | Not empty, at least 8 characters | "Password is required" / "Password must be at least 8 characters" |
| `validateConfirm` | Not empty, equal to the password field | "Please confirm your password" / "Passwords do not match" |
| Gender (inline in the screen) | A value must be selected | "Please select your gender" |

The forms use `AutovalidateMode.onUserInteraction`, so a field is validated after the user touches it rather than showing errors on a fresh form.

## Project structure

```
lib/
├── main.dart                          # App entry point, MaterialApp, theme, starting screen
├── controllers/
│   └── controller.dart                # Form keys, text controllers, validators, UI state
├── screens/
│   ├── registration_screen.dart       # Sign-up form
│   └── login_screen.dart              # Sign-in form
├── theme/
│   ├── app_colors.dart                # Color constants
│   └── app_theme.dart                 # Material 3 ThemeData
└── widgets/
    ├── app_logo.dart                  # Circular icon header
    └── app_text_field.dart            # Reusable styled TextFormField
```

## How it works

### The controller

`Controller` extends `ChangeNotifier` and holds everything the forms need:

- **Form key:** a `GlobalKey<FormState>` used to validate the whole form at once
- **Text controllers:** one `TextEditingController` each for name, email, phone, password and confirm password
- **UI state:** whether each password is hidden, whether the terms are accepted, the selected gender and whether "Remember me" is on
- **Validators:** the functions listed above
- **Actions:** `togglePassword()`, `toggleConfirm()`, `toggleTerms()`, `setGender()`, `toggleRememberMe()`, `validateForm()` and `login()`

Every action that changes UI state calls `notifyListeners()`.

### Rebuilding only what changed

Each screen creates its own `Controller` in its `State` object and disposes it in `dispose()`. Widgets that depend on controller state are wrapped in a `ListenableBuilder`:

```dart
ListenableBuilder(
  listenable: _controller,
  builder: (context, _) => AppTextField(
    obscureText: _controller.obscurePassword,
    suffixIcon: IconButton(onPressed: _controller.togglePassword, ...),
    ...
  ),
)
```

When the user taps the eye icon, the controller calls `notifyListeners()` and only that password field rebuilds. The rest of the form, and the text typed into it, is untouched. The same approach is used for the gender dropdown, the Terms checkbox and the Remember me checkbox.

### Where logic lives

| Concern | Location |
|---|---|
| Validation rules and form state | `Controller` |
| Snackbars and navigation (they need a `BuildContext`) | The screens |
| Colors and component styling | `theme/` |
| Repeated UI pieces | `widgets/` |

### Reusable widgets

- **`AppTextField`** wraps `TextFormField` with a label, hint, prefix icon, optional suffix icon, validator, keyboard type and obscure-text flag. Border, fill and error styles come from the theme, so the widget has no styling of its own.
- **`AppLogo`** is a `CircleAvatar` with a tinted background and a centered icon. Its `radius` and `icon` can be changed.

## Theming

`AppTheme.light` (`lib/theme/app_theme.dart`) is a Material 3 theme seeded from the primary color in `app_colors.dart`:

| Color | Value |
|---|---|
| Primary | `#1E3A8A` (navy blue) |
| Background | `#F3F5F9` (light grey-blue) |

It styles:

- **Inputs:** white fill, 12px rounded borders, grey when idle, primary (2px) when focused, red on error
- **Elevated buttons:** primary background, white text, 12px rounded corners, 16px vertical padding
- **Text buttons:** primary color
- **Checkboxes:** filled with the primary color when selected
- **Snackbars:** floating

To re-brand the app, change the color constants in `app_colors.dart`.

## Getting started

### Prerequisites

- Flutter SDK compatible with the Dart SDK constraint in `pubspec.yaml` (`^3.13.7`)
- An Android emulator, iOS simulator, desktop target or a physical device

### Run the app

```bash
git clone <[your-repo-url](https://github.com/Ki-eng/registration_screen)>
cd registration_screen
flutter pub get
flutter run
```

The project has no third-party dependencies, only Flutter itself and `cupertino_icons`.

