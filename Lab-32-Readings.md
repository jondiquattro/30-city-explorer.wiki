
lab 32 readings:
In react the form events are handled by the components while non-react lets the dom handle the events

Each input field has its own component which is managed by the form component state.

uncontrolled forms let each form component control its own state which is updated usinf refs

uncontrolled forms are not encouraged due to the temptation to use out dated technology ie jquery

it is a good practice to keep controlled forms in a form component and render in main via <formContainer/>

the structure is app > form container (which contains a state for each component)>input component
