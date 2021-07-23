# Understanding CASSIE's modules
Cassie was first developed with a to coastline analysis.
So, our first module is the shoreline analyst.

## The shoreline
The first module is an automatic shoreline detection using the normalized difference water index (NDWI) together with Otsu image segmentation algorithm. The satellite-derived shorelines are analyzed for a set of user-defined cross-shore transects along which several statistical analyses are performed. 

This module follows the following process:
1. If there is any coastline it is removed (this behavior will still be modified)
1. The `requestCoastlineInput` function is called which:
   1. Allows the user a new filter on selected images
   1. Ask him to draw a polyline
   1. Opens a popup that asks the user for extra information to configure the algorithm
1. In sequence, the orthogonal transects are generated
1. And finally the coastline analysis is performed

The code for this analyst is concentrated in the [`handleAnalyzeCoastline`](https://github.com/lia-univali/cassie/blob/a6f4ed5012ccd567e578e59f4a1124aa5175ade4/src/store/ducks/imagery/saga/shoreline.js#L199) function.

## The technology
Cassie uses [react-redux-saga](https://redux-saga.js.org/) stack for handling events.
So, for adding new modules one must create all the dispatch->saga->fetch->reducers flow, so the front-end can call it.

## Creating a new module
To create a new module THAT DOES IMAGES PROCESSING, you must:
### Create the module main file (handler)
Create the module file at [src/store/ducks/imagery/saga](https://github.com/lia-univali/cassie/tree/master/src/store/ducks/imagery/saga). Here you must use a descriptive name like "shoreline" or "glacial"
it should look something like this:
```js
import { call } from "redux-saga/effects";
const test = function() {console.log('this is my module')}
export const handleMyModule = function* () {
  yield call(test);
}
```
### Setup the storage
Now, we must create a unique type to describe our modules action. And call our action.
we do it at [src/store/ducks/imagery/header.js](https://github.com/lia-univali/cassie/blob/master/src/store/ducks/imagery/header.js)
```js
export const Types = duckify(namespace, store, [
  "PUSH_IMAGE",
  // ...
  "MAKE_WHAT_MY_MODULE_DOES",
]);
//...
export const Actions = {
  //...
  myModule: () => ({
    type: Types.MAKE_WHAT_MY_MODULE_DOES,
  }),
}
```
### Setup the saga
Then, you must setup the saga. To do so, you should import your new handler at [src/store/ducks/imagery/saga/index.js](https://github.com/lia-univali/cassie/blob/master/src/store/ducks/imagery/saga/index.js)and explain to the saga library how it should work with it.
```js
// ...
import * as MyModule from "./mymodule";

const root = function* () {
  yield all([
    // ...
    takeLeading(Types.MAKE_WHAT_MY_MODULE_DOES, MyModule.handleMyModule),
  ]);
};
//...
```
### Create a button
Finally, we must create a button that calls the saga.
A good place to do it is at [src/app/components/map/ActionList.jsx](https://github.com/lia-univali/cassie/blob/master/src/app/components/map/ActionList.jsx), creating a new ListItem.





