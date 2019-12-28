Synthetic Objects (SO) are wrappers of Discord objects, such as a `Message`, `Channel`, etc. They offer an interface with improved functionality. Synthetic Objects are designed to be modular, that means they can be replaced with community made interfaces.

SOs are injectables that are scoped as `Scope.SYNTHETIC`. That means they are injectables that can only be injected into plugin methods.

SOs are inspired by [React's synthetic events](https://reactjs.org/docs/events.html). **This feature is still in development and it's only a proof of concept so far. We don't recommend using it unless you know what you are doing or want to contribute to the project.**

Currently, only the logic for injecting SOs has been implemented. Their functionality is still very poor. If you'd like to see any functionality added to SOs please open an issue.