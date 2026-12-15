# GitHub Profile Viewer

A React Native app built with Expo that signs in to the **GitHub REST API** with a personal access token and shows the user's profile, their repositories and the issues assigned to them. The layout adapts to portrait and landscape orientation.

Assessment AT3 for Instituto Infnet's Computer Engineering degree, December 2024. The interface text is in Portuguese.

## Screens

| Screen | GitHub endpoint | What it shows |
| --- | --- | --- |
| Authentication | none | Field for a personal access token; the token is saved with AsyncStorage |
| User info | `GET /user` | Avatar, name, username and bio, with buttons to the next two screens |
| Repositories | `GET /user/repos` | Name, description and main language of each repository |
| Assigned issues | `GET /issues` | Title, repository and state of each issue assigned to the user |

Each list shows a loading indicator while fetching and a message when there is nothing to display.

## Tech stack

| Area | Technology |
| --- | --- |
| Framework | React Native 0.76, Expo SDK 52, React 18 |
| Navigation | React Navigation 7 (native stack) |
| Data | GitHub REST API through `fetch` with token authentication |
| Storage | `@react-native-async-storage/async-storage` |
| Responsive layout | `useWindowDimensions` switches styles between portrait and landscape |

## Project structure

```
App.js                    entry point
navigation/               stack navigator: Auth → UserInfo → Repositories / Issues
screens/
  Auth/                   token input
  UserInfo/               profile screen
  Repositories/           repository list
  Issues/                 assigned issues list
components/
  RepositoryItem/         one repository card
  IssueItem/              one issue card (extracts owner/repo from the API URL)
```

## Running locally

Requirements: Node.js 18+ and the Expo Go app on a phone, or an Android/iOS emulator.

```bash
git clone https://github.com/Gabriel5595/24E4_3_AT3.git
cd 24E4_3_AT3
npm install
npm start
```

To sign in, create a [personal access token](https://github.com/settings/tokens) with read access to your profile, repositories and issues, then paste it on the first screen.

## What I practised

- Calling an authenticated REST API and handling loading, empty and error states
- Persisting data on the device with AsyncStorage
- Stack navigation between screens
- Responsive layouts that react to device rotation
