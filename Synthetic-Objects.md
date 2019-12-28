Synthetic Objects (SO) are wrappers of Discord objects, such as a `Message`, `Channel`, etc. They offer an interface with improved functionality. Synthetic Objects are designed to be modular, that means they can be replaced with community made interfaces.

SOs are injectables that are scoped as `Scope.SYNTHETIC`. That means they are injectables that can only be injected into plugin methods.

SOs are inspired by [React's synthetic events](https://reactjs.org/docs/events.html). **This feature is still in development and it's only a proof of concept so far. We don't recommend using it unless you know what you are doing or want to contribute to the project.**

Let's take a look at how to use synthetic objects:

```ts
@DiscordialPlugin()
export class PrefixPlugin {
  @BindEvent(DiscordEvents.MESSAGE)
  public async runCommand(
    // SOs must always come before the default parameters.
    @Message() syntheticMessage: SyntheticMessage,
    // But you can still make use of the default parameters from the Discord event listener.
    message: Message,
  ): Promise<void> {
    // syntheticMessage.entity === message
  }
}
```

One thing to notice is that not all SOs are available. Only entities that can be decomposed from the discord event listener parameters are available.

For example, a `Message` entity, which is a parameter from the Discord event `"message"`, has the `channel` and `guild` properties. That means the following synthetic objects would be available:
  * `SyntheticMessage`, by using the `@Message()` decorator.
  * `SyntheticChannel`, by using the `@Channel()` decorator.
  * `SyntheticGuild`, by using the `Guild()` decorator.

Using the `Emoji()` decorator would not give an `SyntheticEmoji` because it's not available as one of the parameters of a `message` event.

**Currently, only the logic for injecting SOs has been implemented. Their functionality is still very poor. If you'd like to see any functionality added to SOs please open an issue.**