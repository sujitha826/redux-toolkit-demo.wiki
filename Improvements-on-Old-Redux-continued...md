## Handling Async Thunks and external Actions using Extra Reducers
The last property of the parameter object that goes into createSlice() is extraReducers, extraReducers allows us to respond to actions defined elsewhere and not in the reducers section of this Slice, the most common of which is responding to Async Thunks, examples of which will be shown below, or responding to actions defined in other reducers.

export const fetchUsersSlice = createSlice({
    name: "users",
    initialState,
    reducers: {
        // standard reducer logic, with auto-generated action types per reducer
    },
    extraReducers: (builder) => {
        // Add reducers for additional action types here, and handle loading state if needed
        builder.addCase(fetchUsers.pending, (state) => {
            state.loading = 'pending';
        })
        builder.addCase(fetchUsers.rejected, (state) => {
            state.loading = 'failed';
        })
        builder.addCase(fetchUsers.fulfilled, (state, action: PayloadAction<any>) => {
            // Add users to the state array
            // console.log(action.payload);
            state.entities = action.payload;
            state.loading = 'succeeded';
        })
    },
});

In the above snippet, fetchUsers is the thunk function using Async Thunk of RTK as given below:

export const fetchUsers = createAsyncThunk("api/fetchuser",
    async (id: number) => {
        try {
            const response = await axios.get(`https://jsonplaceholder.typicode.com/users`, {
                withCredentials: true,
            });
            console.log("API-response", response.data, typeof (response.data));
            return response.data;
        }
        catch (err) {
                 return err;
        }
    }
);


The extraReducers property leads to a callback function which provides the builder object as its argument, and this object has 3 functions addCase(), addMatcher() and defaultCase(), here used as a simpler addCase(). This addCase() function takes two arguments, a promise condition of Async Thunk(pending, fulfilled or rejected) declared earlier, the second function is a reducer function, where you can change state based on the action payload.


If uses addMatcher(), it also takes 2 arguments, a matcher function which according to the RTK docs should be a “type predicate” function, but what this means is that the function needs to return true for whatever type it receives as an argument, the second function is a reducer function where you can change state based on the action payload. isAnyOf(), which is a matcher function provided by RTK, this function is basically like an || ( Logical OR ) operator, returning true if even one of the arguments matches and the reducer function is called, and the values in the state are changed or set accordingly. Here many of the actions from the 3 Async Thunks have the same state changes.


.addMatcher(isAnyOf(isAuth.fulfilled, Login.fulfilled,RegisterThunk.fulfilled),
        (state, action) => {
          state.isLoading = false;
          state.user = action.payload;
          state.isAuthenticated = true;
        }
)

## Slice File Exports
At the end of the Slice file, where we export our generated actions from the reducer object as:
export const { saveTheme, resetTheme } = themeSlice.actions;
and finally the slice itself to be added to the store.js file.
export const themeSlice = createSlice({
    name: "theme",
    initialState,
    reducers: {
saveTheme:(state:ThemeState,action: PayloadAction<ThemeStateValue>) => {
            state.value = action.payload;
        },
      resetTheme: (state: ThemeState) => {
            state.value = initialState.value;
        }
    },
});
Add this slice in store.js file:
export const store = configureStore({
    reducer: {
        theme: themeSlice.reducer,
        lang: langSlice.reducer,
    },
});


## Using the Redux State Store in Components
Accessing your Redux global state store in a component was always the most boilerplate-y part of old Redux, needing propType declarations for every piece of state and action you needed to use, and MapStateToProps and MapDispatchToProps callbacks to be written and supplied to the connect() function that would wrap around your component.

Redux Toolkit simplifies this immensely to just the usage of a simple useSelector hook to import pieces of state into your component, and simple imports of actions and usage of the useDispatch hook to dispatch these actions, to MapXToProps, no PropType declarations and no connect() HOC.

import { useDispatch, useSelector } from "react-redux";
import authSlice, { selectError, clearError, selectAuth } from "./authSlice";
function Login({buttonClicked}) {

    const [email, setEmail] = useState("");
    const [password, setPassword] = useState("");
    const dispatch = useDispatch();
    const error = useSelector(selectError);
    const auth = useSelector(selectAuth);

    useEffect(() => {
        buttonClicked(false);
        dispatch(clearError());
    },[])


    const handleSubmit = () => {
        const data = {'email':email, 'password':password};
        dispatch(LoginService(data));
    }

    return (
        {/*Login Component Elements go here*/}
    )
}

export default Login;

This results in a much more slimmed down component, with all the boiler plate cruft removed.

### ## Conclusion and Thoughts
Redux Toolkit is probably the most impactful upgrade of a software library that massively improves usability, developer experience and removes pretty much most of the boilerplate.
RTK is also a part of the overall transition of React development away from Class Components to Functional Components and Hooks, something which even other prominent React libraries like React-Router have done with their recent v6 release, along with the general trend of moving towards TypeScript by the React Community( Redux Toolkit is built using TypeScript ).
