# For backend contributions:
**How to obtain source code:**
Please navigate to this repository: [link](https://github.com/aiillssa/Husky-Hustler-Backend) and clone it to retrieve our source code.

**Directory layout:**
Our directory follows a model view controller structure. All of the relevant development directories are in the src directory.

* Config:
> This directory contains our configurations. It includes our CORS configurations and our TypeORM DataSource connection.
* Controller:
> This directory contains controllers used to communicate with our database to receive and post data. We have 4 controllers for users and shops that support basic CRUD operations, blobs (for image storage), and google sign up / sign in.
* Middleware
> This directory contains our middleware. Currently, it consists of validators we use to verify data sent from the frontend before we send it to our database as well as a prepareProducts middleware which validates products passed in.
> We also have a logger to keep track of requests
* Models
> This directory contains our TypeORM entity classes. This defines our database schema. A visual representation is provided in the architecture directory.
* Routes
> This directory has all of our relevant API routes for accessing/interacting with each resource.
* Test
> This directory contains our unit tests.
* Server.ts: This file is the setup of our Express server, specifying our database connections and middleware/routers.
Our database is hosted on Azure.

**How to build:**
Run `npm run build`.

**How to run:**
Run `npm run dev`. The server will be on `http://localhost:8088`

**How to test the software:**
To test software, make sure to run `npm run test`. This will run tests written in server.test.ts. The tests will also run automatically when pushing branches to main.

**How to write tests:**
Please put tests inside server.test.ts. Use httpMocks to create mock requests to test routes. Make sure to call `AppDataSource.destroy()` after writing tests to clear input. Make sure each unit test is created using `it()`. Make sure the tests for a specific feature is created using `describe()`

**Building:**
Make sure to run npm install before building to ensure node modules are up to date. Also make sure your node version is 20.18x. 

**Note for running:**
You may have to run the following command if your machine does not recognize the type of jsonwebtoken:
`npm i --save-dev @types/jsonwebtoken`

