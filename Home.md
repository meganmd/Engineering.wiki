Documentation and Helpful Resources:

Everything is Javascript!!!
"this" in JavaScript: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this


Explanation of how application is structured: https://www.fullstackreact.com/articles/using-create-react-app-with-a-server/
Example: https://github.com/fullstackreact/food-lookup-demo

We are running Node JS backend with SQLite database and Express server.

Introduction to Node: https://www.tutorialspoint.com/nodejs/index.htm
Common things you need:
 * Run "npm install" inside Engineering and inside react-practice to fix dependencies.
 * You can run a single Javascript file with the command "node myjavascriptfile.js"
 * Package.json has configuration, including a list of the dependencies.
 * If you want to add a library, run "npm install library-you-want-to-add --save" The save flag makes sure your new dependency is in the package.json

We're using the sqlite3 Node library to access our database. API documentation: https://github.com/mapbox/node-sqlite3/wiki/API
Common things you need:
 * db.run is for any command you don't need to return output from. Insert, update, delete, drop table, create table.
 * db.get gets the first row of a select.
 * db.all gets all rows of a select. 

Our database server is Express. Documentation: https://expressjs.com/en/api.html
getting parameters: https://scotch.io/tutorials/use-expressjs-to-get-url-and-post-parameters


Frontend:
We're using React JS from Facebook
* Documentation: https://facebook.github.io/react/docs/hello-world.html
* React Developer Tools for chrome: https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en
* SVG maker if we want pretty icon things: http://editor.method.ac/

Jest and Enzyme (testing components):
We're using Jest from Facebook
* Documentation: https://facebook.github.io/jest/docs/getting-started.html#content
* Helpful tutorial: https://www.sitepoint.com/test-react-components-jest/
We're also using enzyme from Airbnb, which makes testing components easier
* Documentation: http://airbnb.io/enzyme/index.html
