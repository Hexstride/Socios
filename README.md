# Socios

A React Native social app prototype. The app routes users through sign-in or registration, then opens a tabbed interface with a feed, post composer and profile.

**Status: incomplete.** Several screens import `../Fire`, but the [app directory](AwesomeProject/) does not contain that module. A fresh checkout cannot bundle the app until the Firebase integration is restored.

## Follow a post through the app

1. [PostScreen.js](AwesomeProject/screens/PostScreen.js) opens the image picker and passes trimmed text and a local image URI to `Fire.shared.addPost`.
2. The missing module is responsible for handling that call. Its upload and storage behavior cannot be verified from this checkout.
3. [HomeScreen.js](AwesomeProject/screens/HomeScreen.js) reads the Firestore `posts` collection and renders a list.

## Screen map

| Area | Implementation |
| --- | --- |
| [Navigation](AwesomeProject/App.js) | Switches between authentication and the main tabs. |
| [Loading](AwesomeProject/screens/LoadingScreen.js) | Checks the current user and listens for authentication changes. |
| [Profile](AwesomeProject/screens/ProfileScreen.js) | Displays the user's name and a logout action. |
| [Messages](AwesomeProject/screens/MessageScreen.js) and [notifications](AwesomeProject/screens/NotificationScreen.js) | Placeholder screens. |

## Development notes

The [package manifest](AwesomeProject/package.json) targets React Native 0.61.5, React 16.9, Expo 36 and Firebase 7. Use a compatible legacy toolchain. The native projects are in [android](AwesomeProject/android/) and [ios](AwesomeProject/ios/).

Run the package scripts from `AwesomeProject/` after installing dependencies. Restore the missing module and configure a development Firebase project before launching.

| Command | Purpose |
| --- | --- |
| `npm start` | Start Metro. |
| `npm run android` or `npm run ios` | Launch the native app from a second terminal. |
| `npm test` | Run Jest. |
| `npm run lint` | Run ESLint. |
