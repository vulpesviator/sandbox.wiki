If you're following along with me during the React Preview lessons during office hours, make sure you follow these instructions to make sure you're on version 17 of React. That's the one we're using in this class.

- Important: `create-react-app` now automatically uses the latest release of React, version 18. Due to several conflicting packages with React version 18, follow the steps below to ensure that all activities work as intended.
     - Delete the `package-lock.json` file and `node_modules` folder from the `client` directory.
     - Downgrade `react` to 17.0.2 inside of the `package.json` file.
     - Downgrade `react-dom` to 17.0.2 inside of the `package.json` file.
     - Downgrade `@testing-library/react` to `^11.1.0` inside of the `package.json` file.
- Your package.json file should look like the following:

```
"dependencies": {
    "@testing-library/jest-dom": "^5.16.4",
    "@testing-library/react": "^11.1.0",
    "@testing-library/user-event": "^13.5.0",
    "react": "17.0.2",
    "react-dom": "17.0.2",
    "react-scripts": "5.0.1",
    "web-vitals": "^2.1.4"
},
```

Run `npm install` to ensure that your project is now running React version 17.