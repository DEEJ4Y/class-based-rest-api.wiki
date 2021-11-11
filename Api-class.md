# Api class

Used to create an API with a base route.

## Options

`routePrefix`: Used to add a prefix to all APIs under this route.

## Functions

`addModelData(<ModelData>)`: Adds an instance of `ModelData` to the Api.

`initRouters(<express app>)`: Creates API routes for all `ModelData` that has been added to the API.