This page describes the overall file structure of the project and other conventions which will be used.

# Program Structure
## Redux
```
├── redux_comp
│  ├── redux_comp.dart // for exporting commonly used files such as app_state.dart
│  ├── app_state.dart // the store
│  ├── actions // where all actions/reducer combos will go
│  ├── models // where all models for different parts of the appstate go
```
### General folder structure
```
├── apps
│  ├── app
│   ├── lib
│    ├── main.dart // main dart file, only there as an entry point to the rest of the app
// routes are also defined there
├── libs // contains all sub libraries such as redux and pages for different views
│  ├── package // a package contains files relevant to a certain feature
│   ├── lib
│    ├── pages // folder containing the various pages
│    ├── widgets // folder containing custom widgets used in app
│    ├── methods // functions used to populate pages e.g. generate a list of widgets to use
│   ├── tests // folder where all tests go
```
### Current folder structure
```
├── apps
│  ├── app
│   ├── lib
│    ├── main.dart //main dart file, only there as an entry point to the rest of the app
├── libs
│  ├── amplify //integration with AWS Amplify 
│  ├── consumer //consumer specific components
│  ├── general //shared screens between tradesman and consumer
│  ├── redux_comp //where redux pattern components are stored
│  ├── tradesman //tradesman specific components
```

# Branches and Pull Requests
## Branching Strategy
[Git Flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow#:~:text=Gitflow%20is%20a%20legacy%20Git,software%20development%20and%20DevOps%20practices.) will be used as the branching strategy

# Versioning
Semantic versioning will be used.
For an explanation on semantic versioning see [here](https://semver.org/)

# Conventions
Flutters naming conventions will be followed.
## Common Conventions
- Classes are PascalCase
- Functions and variables are camelCase
- Files are names using snake_case

## Redux Conventions
- Actions are postfixed with 'Action' e.g. ExampleAction
- Each action will have its own file also postfixed with Action e.g. example_action.dart

## Commit Conventions
Gitmoji will be used for every commit message.

# Pull Requests
Every Pull Request will require:
* A gitmoji
* What feature it involves
* A short description about the PR
* The necessary labels (to be decided later)
* A reviewer which is not the person who made the pull request.

# Projects
Every demo will have its own project board e.g. demo1 and every feature/subsystem will have its own project e.g LoginPage