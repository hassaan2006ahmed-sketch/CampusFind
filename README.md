# CampusFind - Android Application Development Assignment 2

A beginner-friendly Android Studio project built with **Java and XML**.

## Included screens
- Splash
- Login
- Register
- Forgot Password
- Reset Password
- Dashboard
- Profile and Logout

## Requirements
- Android Studio (recent stable version)
- JDK 17 (Android Studio's bundled JDK is recommended)
- Android SDK Platform 35 (or allow Android Studio to install it)
- Internet connection for the first Gradle sync

## Open the project
1. Download and extract the ZIP file.
2. In Android Studio, choose **File > Open**.
3. Select the main `CampusFind_AAD_Assignment2` folder (the one containing `settings.gradle`). Do not select the ZIP or the `app` subfolder.
4. Wait for Gradle Sync to complete. If Android Studio asks to install SDK components, accept the installation.
5. Open **Tools > Device Manager**, create a Pixel phone emulator, and start it.
6. Select the `app` run configuration and the running emulator in the top toolbar, then click the green **Run** triangle.

## Demo use
1. On the splash screen, tap **Get Started**.
2. Tap **Create an account**.
3. Register with a name, valid email, and password of at least 6 characters.
4. Return to Login and sign in using the same email and password.
5. Open Profile from the dashboard. Test Logout to return to Login.
6. Forgot Password checks the locally registered email and opens a simulated reset screen. No email is actually sent.

## Important scope note
This is a front-end/authentication-flow assignment demonstration. Login and registration are stored locally with Android `SharedPreferences`; there is no server/backend. The Dashboard's Report Lost, Report Found, and Browse Items cards show a message only; full item posting and search are not implemented.

## Project package
`com.example.campusfind`
