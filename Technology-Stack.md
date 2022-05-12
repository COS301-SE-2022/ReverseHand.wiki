# Frontend
The frontend will make use of Flutter.
An attempt to use AdobeXD along with built in plugins to autogenerate the UI for the app.

# Backend
The backend will heavily rely on AWS services, specifically AWS Amplify (not including Cognito).
Amplify is just a wrapper around other AWS services, our specific uses for it will be the database and the api to connect to.

# Testing
Flutter/Darts built in testing environment will use.

# Repo
Nx along with the nxrocks plugin will be used.
The nxrocks plugin gives Nx flutter capabilities.

# Design
The app's state will be managed using the [redux](https://redux.js.org/) design pattern. More specifically a modified one as we do not make use of middleware instead we use asynchronous reducers as it is easier to work with. \ \
Our API is making use of [GraphQl](https://graphql.org/).

# Notable Dependencies
[async_redux](https://pub.dev/packages/async_redux): \
It is a wrapper around the design pattern with special functionality pertaining to flutter such as rebuilding widgets after the store has changed. It differs from the traditional redux pattern by forgoing middleware and allowing asynchronous functions inside the reducer thereby allowing API call logic to be placed into the reducer.

Amplify Dependencies: \
The below dependencies are specifically for Amplify's integration into flutter. \
[amplify_flutter](https://pub.dev/packages/amplify_flutter) \
[amplify_datastore](https://pub.dev/packages/amplify_datastore/example) \
This will most likely be removed as we don't plan on using the datastore functionality but more research is required. \
[amplify_api](https://pub.dev/packages/amplify_api)