Welcome to the website wiki -- Coming Soon!

<!-- Because we are using redux, all the app state lives in a Redux store. Each React component renders itself according to the data in the redux store. On various user events, a dispatch is sends an action to Redux's reducer. The reducer takes the action and current state and produces a new state, which triggers a re-render. Part of the state is sent back to the firestore database when it is updated so that it can persist across sessions and devices.

Here is an example of some of the 
<pre style="line-height:1.3">
Redux Store
├─firebase
│ ├─.auth [id, name, etc]
│ └─.profile [what you've memorized, etc.]
│
├─firestore.data
│ └─.memoryResources [video urls & metadata by book/ch/verse]
│
└─mode [playful or admin]
  └─Playful
    ├─View
    ├─View selected
    ├─History
    └─Path


React Components
App (switch between modes & login)
└─Playful Mode (switch between views)
  ├─Module Selector
  ├─Palace
  ├─Adventure Path
  └─Activity


Firebase Cloud functions
	Create users / permissions
	Update from subscription
</pre> -->

<!--
# More From Create React App

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### `npm test`

Launches the test runner in the interactive watch mode.<br>
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### Making a Progressive Web App

This section has moved here: https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app

### Code Splitting

This section has moved here: https://facebook.github.io/create-react-app/docs/code-splitting

### Analyzing the Bundle Size

This section has moved here: https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size

### Advanced Configuration

This section has moved here: https://facebook.github.io/create-react-app/docs/advanced-configuration

### Deployment

This section has moved here: https://facebook.github.io/create-react-app/docs/deployment

### `npm run build` fails to minify

This section has moved here: https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify

-->