# React-Native-Practice - Monorepo

A collection of React Native applications. Each Git branch contains a different app; branches are independent snapshots of separate projects that share this repository for convenience.

# Structure
Each branch is a self-contained React Native app (named below).
Main branch contains this README and shared repository configuration (CI, templates, CONTRIBUTING).
Apps keep their own package.json, native config, and README where needed.
# Branches (examples)
guess-number-app
list-app
meal-app

# Quick start (per-branch)
Checkout the branch for the app you want:
```
git fetch origin
git checkout
```
Install dependencies:
```
npm install OR yarn
```
Run on Android:
```
npx react-native run-android
```
Run on iOS:
```
npx pod-install ios
npx react-native run-ios
```
