# Tools and languages used in this project

|Tool| Description |
|---|---|
| NodeJS | JavaScript runtime that allows you to execute JavaScript code on the server-side. It's used to build scalable and efficient network applications, such as web servers.|
| ExpressJS | Web application framework for Node.js. It simplifies the process of building robust and efficient web applications by providing a wide range of features and tools. |
| HandlebarsJS | Templating engine that simplifies the generation of dynamic HTML content. It allows you to create reusable templates for your web pages.|
| CSS | Stylesheet language used for describing the presentation of web pages, including elements like colors, layouts, and fonts. It's used to style and format your web pages.|
| Node-fetch | JavaScript library that allows you to make HTTP requests from a Node.js application. It's used to fetch data from external sources.|
| Plotly | Open-source JavaScript library for creating interactive, web-based data visualizations. |
|PostgreSQL | PostgreSQL is a powerful, open-source relational database management system (RDBMS). It's used for storing and retrieving data.|
| OpenWeatherMap API | Weather data provider that offers an API for accessing weather information. |
| Porssisahko.net | Finnish site for monitoring electricity prices, that offers an API for accessing electricity price data. |

# Node.js Installation
Node.js can be installed from https://nodejs.org/en/download. In a production environment, it's recommended to use the latest LTS version.

## Global Libraries
During application development, it's advisable to run the application using the nodemon command. It restarts the server whenever the application code is saved. The installation is done globally, making the nodemon command available for all projects without the need to install it separately for each project. The installation is performed using the command `npm install nodemon -g`.

### Setting up a New Project
Library dependencies required for the application are not stored in the GitHub repository. To allow others to build the application using the correct libraries, a `package.json` file is created with the necessary information about the application and the libraries it uses. This can be created using the `npm init` command. The command prompts the user for some information about the application, such as the version number and repository URL. If the application uses external libraries, they can be installed from the npm repository using the `npm install library-name` command. The install command can be shortened to `i`.

### Express and Express Handlebars
In this exercise, a server is created using the **Express server library**, and **Express Handlebars** is used as the template engine. They are installed at the beginning of the project with the following commands: `npm install express` and `npm install express-handlebars`.

For the project, a directory structure is created as follows:

* A `public` directory in the root directory of the project (repository).
* Subdirectories within the public directory: `css, javascript, images, and icons`.
* A `views` directory in the root directory of the project.
* A `layouts` directory within the views directory.
* If the default library configurations are used, a file named `main.handlebars` is created in the layouts directory to store common page properties (head). Actual pages are created in the `views` directory, with the file type specified as `.handlebars`.