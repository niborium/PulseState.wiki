To work with multiple states in PulseState, you can create separate objects for each state you want to manage, and use the state management functions on those objects separately. Here's an example of managing two separate states, user and settings, using PulseState:

```
import { getState, setState, subscribe } from 'pulsestate';

const userState = {
  name: 'John Doe',
  email: 'johndoe@example.com',
  isLoggedIn: false,
};

const settingsState = {
  theme: 'light',
  language: 'en',
};

setState(userState); // set the initial user state
setState(settingsState); // set the initial settings state

subscribe((state) => {
  console.log('State changed:', state);
});

setState({ ...userState, isLoggedIn: true }); // update the user state
setState({ ...settingsState, theme: 'dark' }); // update the settings state

```

In this example, we create two separate state objects, userState and settingsState, and set the initial state for each using the setState function. We then subscribe to state changes using the subscribe function, and update each state object separately using setState. When the state changes, the listener function will be called with the updated state object.

You can use the same pattern to manage any number of separate states in your application, keeping the state objects separate and updating them independently as needed.
