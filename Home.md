## Table of Contents
- [Live View](#live-view) <br />

- [Frameworks](#frameworks) <br />

1. [Running App Locally](#running-app-locally) <br />

2. [File Structure](#file-structure) <br />

3. [Understanding Component Control](#component-control) <br />

<br />

----
<a id="live-view"></a>
## Live View
http://ec2-34-229-41-198.compute-1.amazonaws.com
>Last Updated: September 4, 2018

<br />

----
<a id="frameworks"></a>
## Frameworks
- Angular v6.1.5

Documentation: https://angular.io/guide/architecture <br />

Angular "Cheat Sheet": https://angular.io/guide/cheatsheet <br />

- Boostrap v4.1.3 CDN

Documentation: https://getbootstrap.com/docs/4.1/getting-started/introduction/

<br />

----
<a id="running-app-locally"></a>
## Running App Locally
<h4>Prerequisites:</h4>

- Make sure to have NPM installed. <br />

>If not, the link is: https://www.npmjs.com/get-npm .<br />

- Must have Git installed. <br />

>GitHub Desktop application works great for fetching and pushing to and from origin.  Keeps your local repository updated. <br />

<h4>If this is your first time:</h4>

1. Run `npm install -g @angular/cli` to install Angular CLI globally on your machine. <br />

2. Download source from GitHub. <br />

- Navigate to the folder where you want to clone the repo. <br />
- Run `git clone https://github.com/SCCapstone/Seating-App.git` to clone our repo. <br />

3. Run `npm install` to install local dependecies defined in the package-lock.json file. <br />

>This creates your `node_modules/` directory.  If dependencies are added, group mates should be informed to update their local repositories. <br />

<h4>Otherwise:</h4>

1. Navigate to your local source folder in the command prompt. <br />

2. Use `git fetch` or the GitHub Desktop application to make sure your repo matches our GitHub. <br />

3. Type in the command `ng serve -o` and this will open a local webpage with our app. <br />

>The app will automatically reload if you change source files (Once file is saved). <br />

>To Exit the process, press `Ctrl + C` then type Y and Enter on Windows CMD (`Ctrl + C` will work with most other CMD's). <br />

4.  Once your done editing your files, and checks are made, commit and push to GitHub. <br />

<br />

----
<a id="file-structure"></a>
## File Structure

Before `npm install` is ran, this will be what your source looks like.

```
/Seating-App
  /e2e
  /src
```

After `npm install` is ran, our dependencies will be installed into a folder called `node_modules/` and should look like...

```
/Seating-App
  /e2e
  /node_modules
  /src
```

<h3>/e2e</h3>

>Used by Angular for core struture. <br />

<h3>/node_modules</h3>

>Contains all core files used by our Dependencies.  Dependencies are defined in the .json file. <br />

<h3>/src</h3>

>Most important folder because it contains our entire app. <br />

Eddie's example src folder:

[[/img/filesystem.PNG|File System]]

<br />

----
<a id="component-control"></a>
## Understand Component Control

In the example in the picture below:

[[/img/filesystem.PNG|File System]]

When opening the this app locally, we will see that only the login component shows.

The reason for this can be explained in the `app-routing.module.ts`.

```
const routes: Routes = [
  { path: '', component: LoginComponent },
  { path: 'register', component: RegisterComponent },
  { path: 'dashboard', component: DashboardComponent }
];
```

A path with the value `' '` can be defined as the default path, or the first component to load.  

>For the simplicity of this example, our login component is set to the default.  Eventually the `dashboard` should be set to the default with guards to check if user is still logged in.  And if that guard does not pass, then the routerLink will be directed to the `login` component.

The `Register Component` is called by the login component.  So when the "Register" button is clicked, the routerLink will load the `Register Component` as we see below:

```
<button routerLink="register" class="shadow control-btn ml-4">Register</button>
```

Lastly, for this simplistic example of component control, we want to load our `Dashboard Component`.  This will be loaded when a user logs in.  So when you click login the `dashboard` routerLink is called.

>Again, a guard should be added when the Login button is clicked, to verify if a user exsists and if the correct information has been entered.

Inside the `dashboard.component.html` we see the following:

```
<app-nav></app-nav>
<app-main></app-main>
```
This is calling a child component to be loaded into a parent component.  *Each component should be at max 400 lines of code for ideal load times according to Anuglar.

>Where in the world did you get `app-nav` and `app-main` from!?  This is defined in each components .ts files, below is a snippit of that code:

```
@Component({
  selector: 'app-main',
  templateUrl: './main.component.html',
  styleUrls: ['./main.component.scss']
})
```

`dashboard.component.html` currently does not contain code aside from the calls to each component.  HTML code isnt needed here, as we will just be loading the components, each with it's individual .html, .scss, and .ts.

<br />

## Creating New Components

** Work in progress ** <br />
Run `ng generate component component-name` to generate a new component. <br />
You can also use `ng generate directive|pipe|service|class|guard|interface|enum|module`. <br />

## Building App for Production

** Work in progress ** <br />
Run `ng build` to build the project. <br />
The build artifacts will be stored in the `dist/` directory. <br />
Use the `--prod` flag for a production build. <br />

## Running Unit Tests

** Work in progress ** <br />
Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).

## Running End-to-End Tests

** Work in progress ** <br />
Run `ng e2e` to execute the end-to-end tests via [Protractor](http://www.protractortest.org/).
