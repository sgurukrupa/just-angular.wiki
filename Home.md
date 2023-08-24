Welcome to the just-angular wiki!

This wiki is all about the Angular web development framework.

Just what is Angular? Angular is all about abstracting the web into components. The web componentization movement started a little while ago. Now, there are serious players in this field, e.g., Angular, React, Svelte, Vue to name a few. The native web technologies (HTML, CSS, and JavaScript) have also started out in this direction by introducing the Web Components [specification](https://www.webcomponents.org/specs).

All these different libraries and frameworks have nearly the same concept of what constitutes a component. For example, an Angular component has all the necessary ingredients to make a chunk of HTML look and behave in a specific way wherever it's used or embedded. That's right! An Angular component can be tucked in different places (web pages and locations in the same web page) and still have a consistent look and behavior everywhere. That's pure reusability for you! How does it achieve that? An Angular component has all the required HTML, CSS, and JavaScript tightly encapsulated and is thus able to bring reusability to the table. Before diving into the details, let's get to see an Angular component in action!

Let's start with installing Node.js and the required NPM packages. I suggest using a node version manager like [NVS](https://github.com/jasongin/nvs) to manage installations of different Node versions on your machine.

Install Node.js version 16.17+. Ensure that the version of NPM is 8.19+. Also, run all the code on Chrome version 100+.

When learning and working with Angular, **Angular CLI** is our best friend. "CLI" stands for "Command Line Interpreter." We need to type in various commands on the command line to use the features of the CLI. These commands create new Angular projects, add components to existing projects, etc., and thus makes it very convenient to work with Angular. First, let's start by installing the CLI using the command line: `npm install -g @angular/cli@16.1.0`

Next, let's create a new Angular project. On the command line type:

`ng new booklibrary --prefix bk --defaults --standalone`

After a few moments of typing those seemingly magic incantations, if everything goes well, we will be greeted by the message: 'Successfully initialized git.' We will see a new folder with the name "booklibrary" created. We are ready to go! cd into the folder and on the command line type:

`ng serve`

After a few moments, We will see the message: 'Angular Live Development Server is listening on localhost:4200'. Open the browser and navigate to http://localhost:4200 and, lo! you see your web app up and running.

What magic did the CLI perform to keep the web app running? Open the folder that was newly created by the CLI in an IDE, e.g., VS Code. We will see the following folder contents:

![image](https://github.com/sgurukrupa/just-angular/assets/6065792/dad3457b-702a-4ed8-93d6-966c613bf820)

Let's go back to the `ng new` command. That command creates a new Angular project inside a folder named `booklibrary`. We will come back to what the `--prefix bk --defaults --standalone` options do. But, for now, we see that the Angular project has a project.json file that defines the npm packages that the project depends on. These dependencies are:

1. @angular packages
2. rxjs, a library for using Observables
3. zone.js for change detection
4. Dependencies for developing the application like the CLI, Typescript compiler, Jasmine unit testing tool, etc

The Typescript compiler has its own configuration files in the project folder, tsconfig.json and tsconfig.app.json. They store options required by the Typescript compiler, e.g., there's an option for generating source maps. Source maps allow us to debug our app in the browser's dev console with the original Typescript source code!