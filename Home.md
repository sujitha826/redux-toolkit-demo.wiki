Welcome to the redux-toolkit-demo wiki!

# Differences and Improvements that RTK brings over Old Redux

## File Structure
Before RTK, actions would live in a folder called actions, reducers would live in a folder called reducers and components would have their own folder, while store.js would live in the root src directory.

The new File Structure promoted by RTK follows a “feature” or domain based model, where every feature has it’s own folder, and that folder contains the components, the “slice” file that will contain it’s reducers and async thunks, and an API file that contains the API declarations.

├── App.css
├── App.js
├── App.test.js
├── app
│   └── store.js
├── features
│   ├── auth
│   │   ├── Auth.css
│   │   ├── Auth.js
│   │   ├── LoadingSpinner.js
│   │   ├── Login.js
│   │   ├── Profile.js
│   │   ├── Register.js
│   │   ├── TimedError.js
│   │   ├── authService.js
│   │   └── authSlice.js
│   └── counter
│      ├── Counter.js
│      ├── Counter.module.css
│      ├── counterAPI.js
│      ├── counterSlice.js
│      └── counterSlice.spec.js
├── index.css
├── index.js
├── logo.svg
├── serviceWorker.js
└── setupTests.js

## Redux Store file
The classic Redux store.js boilerplate now has fully slimmed down, Size 0 version of the same store.js file, written now using RTK.
import { configureStore } from '@reduxjs/toolkit';
import counterReducer from '../features/counter/counterSlice';
import authReducer from '../features/auth/authSlice';

export const store = configureStore({
  reducer: {
    auth: authReducer,
    counter: counterReducer,
  },
});

All that arcane boilerplate, reduced to one simple function, configureStore(), which creates the store for you and has out of the box Redux DevTools support( this is a chrome extension that allows you to monitor Redux actions being fired and state changes), along with also doubling up as the root reducer function, where you import the reducers from your features and add them to the global state.

## Action Creators, API Calls, Async Thunks
In old redux , we have to import some pre-declared action types in ALL CAPS, and then manually dispatch actions if our API call is loading, it resolved successfully with some data or it failed with an error, furthermore, for error handling a separate set of action creators and reducers is needed.

RTK provides us with the createAsyncThunk function, this function allows us to do state changes in the reducer without explicitly having to dispatch loading or error actions, If we do want to dispatch a custom error message to the reducer, we can do this by wrapping our async API call in a try catch block, with the catch block returning rejectWithValue() with the error message as it’s parameter.
import { createAsyncThunk } from "@reduxjs/toolkit";
export const Login = createAsyncThunk(
  "auth/Login",
  async (data, { rejectWithValue }) => {
    try {
      const response = await axios.post("/api/users/login", data, headers, {
        withCredentials: true,
      });
      return response.data;
    } catch (err) {
            return rejectWithValue(err.response.data);
    }
  }
);

## Reducers in Old Redux compared with Reducers in an RTK Slice file
A Reducer in old Redux is an anonymous function that contains a switch case statement that returns a state update according to the action type it receives, these state updates are written to comply with Redux’s immutability of state rule, hence the use of the spread (...) operator to return a new object with copies of the previous state items and updated properties from action payload, or depending on the action type, we also have to write manual reducer state update logic for error messages and loading statuses.

RTK implements the Reducer and makes it easier for the developer to write reducer logic compared to old Redux.The Reducer implementation here is the reducer object, which contains functions. You can think of the reducer object as the switch case statement from old Redux, and the functions in this reducer object can be considered the ‘cases’ in the switch statement.

However, unlike in old Redux, you can write code that directly mutates the state, instead of having to return a copy of the current state via the spread operator ... and whatever fields with which you want to update the state from the action.payload, this is done via a library called Immer, which turns your mutable state changes in the reducer functions to immutable state changes that Redux accepts, behind the scenes.This method of writing mutable state changes like you would normally makes it much easier to deal with nested state changes, which is terrible to do using the normal immutable state change via object/array copies. 


Another feature in RTK is that the action creators are auto generated via this syntax export const { clearError } = authSlice.actions, here we export the only reducer function that we have declared, and it can be dispatched in the component in which we import it.

