# Profile Card App

A clean, single-screen Android application built with **Java** and **XML** in Android Studio that displays a modern, responsive profile card with a circular initials avatar, name, role, and styled contact rows.

## Features

- **Circular Avatar with Initials:** Custom oval gradient drawable displaying user initials (`SG`).
- **Profile Details:** Clear typography for name and developer role.
- **Styled Contact Rows:** Dedicated cards with icons for Email, Phone, and Location.
- **Responsive Layout:** Wrapped in a `ScrollView` with `ellipsize="end"` so the UI fits cleanly on narrow screens without overflowing.

## Tech Stack

- **Language:** Java
- **UI / Layout:** XML (`ScrollView`, `CardView`, `LinearLayout`, custom `drawable` shapes)
- **IDE:** Android Studio
- **Package Name:** `com.example.profilecardapp`

## Project Structure

```text
ProfileCardApp/
└── app/
    └── src/main/
        ├── java/com/example/profilecardapp/
        │   └── MainActivity.java
        └── res/
            ├── drawable/
            │   ├── bg_avatar_circle.xml
            │   └── bg_contact_row.xml
            ├── layout/
            │   └── activity_main.xml
            └── values/
                └── strings.xml
