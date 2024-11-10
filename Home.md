# Welcome to the Husky-Hustler-Backend wiki!

(If you want visuals we currently have [2] pages:)
* [Developer Documentation:](https://github.com/aiillssa/Husky-Hustler-Backend/wiki/Developer-Documentation) If you are interested in contributing to our code base
* [User Manual](https://github.com/aiillssa/Husky-Hustler-Backend/wiki/User-Manual) If you are interested in using the actual web application


# Developer Documentation
## For Frontend contributions:
### How to obtain source code: 
Navigate to the [Husky Hustlers Frontend Repository](https://github.com/aiillssa/Husky-Hustlers-Frontend) and clone it. Then, open the README.txt file. From there, open the terminal and navigate to the project’s directory (you should be in ../Husky-Hustlers-Frontend/frontend/ ) and run all the download commands listed in the README file.

### Directory layout:
The code to run the client code is found in the /frontend directory. Within this directory is the src directory, which contains all of our code. Within /src, we have multiple files and directories.

**/components:**

This directory contains all of our components including: /addBusinessPageC, /HomePageC, /LoginPageC, and Navbar.

As the names suggests, 
/addBusinessPage
[User Documentation.pdf](https://github.com/user-attachments/files/17689820/User.Documentation.pdf)
C: contains all the components for our “Add Business” Page. This includes custom button components, input fields, and text links
/HomePageC: contains all the components for our “Homepage”. This includes our custom components for our menu, business display rectangles within /Rectangle1Default, search bar component in /searchBar, search icon in /search, and our settings icon in /settings
/LoginPageC: contains all the components for our login page. This includes custom button components in /Button, sign in input within /InputField, design stuff in /Star_Size16 and /X_Size16, and custom link components in /TextLink.
Navbar.tsx & Navbar.css: Navbar.tsx contains the components of our navigation bar and Navbar.css contains the styling linked to it.

**/pages:**


This directory includes all our pages for our web app:
Add Business Page: displays a form that will allow users to add their business
Homepage: displays a matrix of all the businesses and allows users to search by filter
Login page: a login page that forces users to login before having access to any other pages
Profile page: displays all the user’s information
My Business page: shows the user’s business. If the user does not have a business set up, then it has a button component that directs the user to the Add Business Page

**/utils:**

This directory contains all our api routes with the server.

**App.tsx**

This file maintains the rendering of all our pages.

**Index.tsx**

This file is the root display page that will use App.tsx to render the display.

### How to Build the Software:
Make sure you have cloned the repository and downloaded all the dependencies listed within the README file. Then run:

`npm run build`
`npm start`

### How to test Software:
Run `npm run test`.

### How to add new tests:
Go into the testing file (will be added with what directory it’s in once we set it up) to write the tests. When naming the tests, we will use camelCasing, mentioning the specific route or method it’s testing. 

Eg. retrieveListOfBizzesTest

If there are multiple versions of the same “test” (ie. they test the same route/method), including the specific case it’s testing. 

Eg. retrieveEmptyListOfBizzesTest, retrieveNonEmptyListOfBizzesTest

If it’s testing the same route/method and the same input/output case, then make a note at the very end of the test name with the number of iterations that test is testing on.

Eg. retrieveNonEmptyListOfBizzesTest1, retrieveNonEmptyListOfBizzesTest2

Additionally, on top of all test headers, make sure to add a comment of what the test handles (route/method, case/special cases, and iteration) , any inputs it requires, and any additional information that could be important to understand what the specific case the test is testing.

### How to Build release of the software:
Make sure to call the build code to run all tests (because we are moving our code from React.js to Next.js, this is not set up within our new Repo. This will be updated with the build code once we’ve finished setting everything up)



## For backend contributions:
### How to obtain source code: 
Please navigate to this repository: [aiillssa/Husky-Hustler-Backend: Backend for husky hustler](https://github.com/aiillssa/Husky-Hustler-Backend) and clone it to retrieve our source code.

### Directory layout:
Our directory follows a model view controller structure. All of the relevant development directories are in the src directory.

**Config:**
This directory contains our configurations. It includes our CORS configurations, and our TypeORM DataSource connection. 

**Controller:**
This directory contains controllers used to communicate with our database to receive and post data. We have 2 controllers for users and shops that support basic CRUD operations.

**Middleware**
This directory contains our middleware. Currently, it consists mostly of validators we use to verify data sent from the frontend before we send it to our database.
We also have a logger to keep track of requests

**Models**
This directory contains our TypeORM entity classes. This defines our database schema.

**Routes**
This directory has all of our relevant API routes for accessing/interacting with each resource.

**Test**
This directory contains our unit tests.

**Server.ts: **
This file is the setup of our Express server, specifying our database connections and middleware/routers.
Our database is hosted on Azure.

### How to build:
Run `npm run build`.

### How to test the software:
To test software, make sure to run `npm run test`. This will run tests written in server.test.ts. The tests will also run automatically when pushing branches to main.

### How to write tests:
Please put tests inside server.test.ts. Use httpMocks to create mock requests to test routes. Make sure to call `AppDataSource.destroy()` after writing tests to clear input. Make sure each unit test is created using `it()`. Make sure the tests for a specific feature is created using `describe()`

### Building:
Make sure to run npm install before building to ensure node modules are up to date. Also make sure your node version is 20.18x. 
You may have to run the following command if your machine does not recognize the type of jsonwebtoken:
npm i --save-dev @types/jsonwebtoken


# User Documentation
To get further information and view visuals of how to use this, navigate to the /Husky-Hustlers directory and click on the file /User-Documentation
## Description: 
Husky Hustlers is a web platform that allows University of Washington students to promote, discover, and share their businesses or side hustles locally within the student population. Users can create their own storefronts to display to other users with descriptions, categories, and price information (supporting pictures is a work in progress)

## How to install software:
This application runs on Node 20.18x. To install node, visit this link: [Node.js — Download Node.js®](https://nodejs.org/en/download/package-manager)

If you already have node installed, and it is a different version, download Node Version Manager to switch to version 20.18x.
Here is the guide: [Node Version Manager – NVM Install Guide](https://www.freecodecamp.org/news/node-version-manager-nvm-install-guide/)
Here is a link to the repository: [nvm-sh/nvm: Node Version Manager - POSIX-compliant bash script to manage multiple active node.js versions](https://github.com/nvm-sh/nvm)
To switch versions, type the following command in the terminal: nvm install --<the node version>

Once installed, first clone the [frontend repository](https://github.com/KatharineZhang/Husky-Hustlers-Frontend) and open up the terminal. Type npm install to download the necessary dependencies and follow through the README file.

In addition, please clone this repository to download the server side code: [aiillssa/Husky-Hustler-Backend: Backend for husky hustler](https://github.com/aiillssa/Husky-Hustler-Backend)

For the server: <IDK HOW TO ASK THEM TO SUBMIT THEIR IP??>

## Running the application:
To run the frontend of the app, use: npm run start. Navigate to http://localhost:3000/

For the server side,type npm install to install the necessary dependencies, then type npm run dev in the terminal and execute.

## How to use the software:
1. First, navigate to the page and press the login button.
2. Make sure to enter your UW email address and password.
3. Once logged in you will be redirected to the explore page.
4. <EXPLORE PAGE> This page is a display of relevant shops. Clicking on a shop will navigate to the details page!
5. Here, you can view the shop information, including a basic description, pricing/extra details, products, and contact information (work in progress: images)
6. You can also search by certain categories such as haircuts, crafts, etc to find a specific shop suiting your needs.
7. <SHOP SIGNUP> To add your own shop. The user should click “My Business” on the navigation bar. If the user has not made an account there will be an option of “Add my business”
8. <Adding your business> The “add business page” is a page where you can create your own storefront to display to other users of our application. Please enter a name, description, contact information, and select up to 3 categories. You can also add products.


## How to report a bug:
To report a bug, please submit a new github issue with the “bugs” label. Include a detailed description of input, unexpected/buggy behavior, and expected output associated with the bug.

## Known bugs MIGHT WANT TO MAKE ISSUES FOR EACH OF THESE:

Not able to connect to database:
Ensure the ENV tokens are correct in .ENV and correctly named according to template.ENV.
Make sure you are on UW Wifi (or have your IP address in the firewall)
Continuous integration not working:
Make sure any secrets are updated in the repository under repository secrets
Tests are passing when we try to push incorrectly formatted data
Make sure to call the middleware in your test, and pass in the controller method as the next() function instead of calling the controller method directly!

Relations in the schema are wrong (one-sided, not updating in the foreign key table, etc,.)
Make sure to correctly define the schema relationships, certain relations need to be on both classes, others can be one sided.
Check that we included JoinColumn() when necessary, and did not put it twice in both entities.
Certain SQL queries are not allowed in mssql: CONSTRAINT error
Make sure to turn synchronize to false for a temporary fix
Otherwise, make sure our schema dependencies and constraints are correctly defined (mssql does not support certain operations)

## Pages and Usage 


### Login Page: 
Husky Hustler is a platform designed to help University of Washington students showcase their businesses. Users must click on “Sign in with Google” and login
With their UW email. We require the user to login with this domain to ensure the service is only available to the UW community. After logging in, the user will be redirected to the homepage displaying student business listings and all other businesses added by fellow students.


### Home Page: 
On the homepage, we will display all student businesses entered by business owners on the "My Business" page. At the top right there is a navigation bar where users can switch between the homepage (current page), profile page, and my business page. The page shown above currently is the homepage. Users can search for a business by typing a keyword in the search bar. For example, all cupcake businesses will appear for users searching for "cupcake” in the search bar. Below the search bar, businesses are organized into five categories: Food, Service, Art, Craft, and Resell. Users can click on each category, which will update the whole page to view all businesses in that category. The main section of the homepage shows business details in smaller cards. Each card includes the business owner’s name, business name, a keyword from the owner, and a colored label showing the business type. Each card is clickable. When clicked, users will be taken to a page with more details of that business.

### Business Info Page: 
If a user clicks on a card on the homepage, they will be taken to this page with more detailed information about that business. This page has three tabs: Basic, Other, and Pictures. The Basic tab shows basic information about the business. The Other tab includes details like pricing and additional information. The Pictures tab displays images of the products or services the business offers.The user will be able to click “Husky Hustler” to go back to the homepage to keep exploring. 

### Add Your Business Page: 
When a user clicks on the "My Business" page from the homepage, they will be taken to this page if they haven’t added their business yet. This page is a demo that shows we will ask the user several questions about the business owner and the details of the business they want to list on the homepage.
