# Deploy New Instance

To deploy to a new firebase project, follow these steps:

## Create Firebase Project
1. Go through the creation process of the firebase project.
2. Under the sidebar, go to Authentication -> Sign-in Method and enable "Email/Password".
3. Under "database", create a Firestore instance.
4. Open the original project, and import the "permissions" collection.
5. After importing the "permissions" collection, import the "roles" collection.

## Modify existing project
To deploy to the correct project, do the following:

1. Create a new branch with a way to recognize the branch.
2. Pull the branch, and make the following changes:
- In the ".firebaserc" file, change the default project to the new firebase project name, found in your Firebase project settings.
- In the "src/components/firebase/firebase.js" file, change the config object to use the correct API key, found in the project settings, and change andy reference in the URLs to the project name to the new project name. for the messagingKey, it can either be removed, or change with the one from your new project.

3. Optionally, you can change any messaging in the project to any new wording desired (ex: SSEATS to the new project name)

## Deploy

This can be done by using the fierbase-tools cli. However, it would be recommended to use CircleCI, this way, when you want to update the deployment, merging the master branch into the project branch will update the project. To do this, take the following steps:

1. 

TO FINISH
