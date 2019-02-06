In react mounting is when you make an new node in the virtual dom, for instance when you make a new component and render it, it is mounted to the virtual dom tree, and once everything in the tree is rendered it is then unmounted from the tree.

The updating phase is triggered every time a state changes and consists of getting the derived state, determining if it should update. If the update doesn't need to happen then the component did run runs and either returns true or false.

Higher order components are components that take a component and return a new component.

You can use a callback function to set state. 