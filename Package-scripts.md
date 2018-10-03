## Below is a list of commands you may find useful
### `yarn start`
Starts the application in **production** mode.
You can view the application at `localhost:3001`.

### `yarn dev`
Starts the application in **development** mode.
You can view the application at `localhost:3000`.

The server and client is started in watch mode and any updates will update `localhost:3001` immediately.

### `yarn server` & `yarn client`
Start the server or the client of the application separately.

### `yarn test`
Runs all the tests on the application.

### `yarn build`
This will build the front-end (`client`) files. Creating production ready static files.

### `yarn clean` and `yarn move`
Helper functions used in `yarn build`.

Will clean (remove) the `server/build` directory, and move the `client/build` to `server/build`, _respectively_.

### `yarn deploy`
The full process to deploy the latest version of the application (default setup to deploy to **openode**).