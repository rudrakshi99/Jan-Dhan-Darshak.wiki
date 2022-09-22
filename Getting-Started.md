# Frontend Installation 

### Requirements :scroll:

Your machine should have [Yarn](https://classic.yarnpkg.com/en/docs/install/#windows-stable) or [Npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) installed.

_Note: Preferable versions_



| | Version
--| --
| node | 16
npm | 6
yarn | 1.16
lerna | 4

* Check the node and npm versions by running the following commands.

````
node -v
npm -v
````
* Install lerna globally by running the following command.
````
npm i lerna -g
`````

* Install yarn

````
npm i yarn -g
````

## Installation Steps :walking:

### **1. Fork it :fork_and_knife:**

You can get your own fork/copy of [Frontend](https://github.com/rudrakshi99/Jan-Dhan-Darshak) by using the `Fork` button.

### **2. Clone it :busts_in_silhouette:**

You need to clone (download) it to a local machine using
````
git clone https://github.com/rudrakshi99/Jan-Dhan-Darshak.git
````
> This makes a local copy of the repository in your machine.

Once you have cloned the Jan-Dhan-Darshak repository in GitHub, move to that folder first using the change directory command.

This will change the directory to a folder

````
cd Jan-Dhan-Darshak
````
Move to this folder for all other commands.

### **3. Set it up :arrow_up:**
Run the following commands to see that your local copy has a reference to your forked remote repository in GitHub :octocat:
````
git remote -v
````
By running the above command, you can see that the local copy has a reference to the forked remote repository in GitHub.
````
origin  https://github.com/Your_Username/Jan-Dhan-Darshak.git (fetch)
origin  https://github.com/Your_Username/Jan-Dhan-Darshak.git (push)
````
### **4. Run it :checkered_flag:**
- Install the Dependencies from `npm`
```
$ npm i
```
- Run the Server and see the demo at [https://expo.dev/client](https://expo.dev/client)
```
$ expo start
```

### 5. Build Project :100: 

- Build for Android
```
$ expo build:android
```
- Build for IOS
```
$ expo build:ios
```

