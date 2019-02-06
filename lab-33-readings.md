lab 33 readings:

There is a way to use async and redux

Actions allow you to make async api calls using redux.

by setting state flags like fetching, you are able to load a spinner while your api calls happen which delivers a better user experience (UX)

Thunk is a library that turns async calls into a function which delays the update of state

sometimes it might be beneficial to delay rendering or state change and thunk is a library for handling that.

If you are rendering or changing state based on an api call and you are using redux, the state will change as soon as the reducer sees the api call, but in the event of a 501 or 401 from the api, it might be better to delay the change in state by using a thunk function the is async and will not complete until it is resolved, which delays the change of state giving the developer more control.

There is another library called suspense that allows all the same functionality of thunk.