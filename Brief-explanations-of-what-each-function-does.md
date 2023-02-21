```
import {
  getState,
  setState,
  subscribe,
  undo,
  clearHistory,
  batchUpdate,
  persistState,
} from 'pulsestate';

// Persist the state using localStorage under the key 'myApp'
persistState('myApp');

// Set the initial state object
setState({ count: 0 });

// Subscribe to state changes and log them to the console
subscribe((state) => {
  console.log('State changed:', state);
});

// Update the state object twice using a batch update
batchUpdate((state) => {
  return { count: state.count + 1 };
});

batchUpdate((state) => {
  return { count: state.count + 1 };
});

// Undo the last state change
undo();

// Clear the state history
clearHistory();

// Get the current state object
const currentState = getState();
console.log('Current state:', currentState);
```

And here are brief explanations of what each function does:

-# getState(): Returns a copy of the current state object.  
-# setState(newState): Sets the state object to the provided newState object and calls all listeners subscribed to state changes.  
-# subscribe(listener): Adds a listener function to the set of listeners subscribed to state changes, and returns an unsubscribe function that removes the listener when called.  
-# undo(): Sets the state object to the previous state object on the history array, and calls all listeners subscribed to state changes.  
-# clearHistory(): Clears the history array of previous state objects.  
-# batchUpdate(updateFunction): Groups multiple state updates together into a single batch, and calls listeners only once at the end of the batch. The updateFunction should be a function that takes the current state object as its argument, and returns a new state object with the desired updates.  
-# persistState(key): Persists the state across page refreshes using localStorage under the provided key. Whenever the state changes, the new state is saved to localStorage. When the page is refreshed or reopened, the saved state is loaded and used as the initial state.  