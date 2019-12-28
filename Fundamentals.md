Discordial is built using Typescript and decorators. If you are not familiar with decorators, this might be a good time to read about them [here](https://www.typescriptlang.org/docs/handbook/decorators.html). We also assume basic knowledge of Javascript and Typescript.

### Plugins
Plugins are classes decorated with the `@DiscordialPlugin()` decorator. They are your interface for connecting functionality to discord events. You can also inject custom services or community made services to increase the functionality of your plugin.

Let's take a look at a basic plugin that listens to commands.

```ts
import { DiscordialPlugin, BindEvents, DiscordEvents } from "discordial";
import { Message } from "discord.js";
import { PrefixService } from "./command.service";

@DiscordialPlugin()
export class PrefixPlugin {
  constructor(
    @Inject(PrefixService) private readonly prefixService: PrefixService
  ) {}

  @BindEvent(DiscordEvents.MESSAGE)
  public async runCommand(message: Message): Promise<void> {
    const reply = this.prefixService.runCommand(message);
    if (reply) message.channel.send(reply);
  }
}
```

There are three things happening here:
1) A discordial plugin has been created by making use of the `@DiscordialPlugin()` decorator. However, it still needs to be registered when starting your discordial later.
2) `CommandPlugin` is being injected with a service that adds functionality by using the `Inject()` decorator inside the constructor.
3) By decorating the `runCommand` method with the `@BindEvent()` decorator, every time a `message` event is triggered, `runCommand` will be executed.

### Services
Services are classes decorated with the `@Injectable()` decorator. They can be injected into plugins or other services to further increase functionality or to decrease the complexity of a feature by separating concerns.

On the example below, we see a service that describes the commands of a server.

```ts
import { Injectable } from "discordial";

export class PrefixService {
  private readonly _prefix = "!";

  private hasPrefix(content: string): boolean {
    return content.startsWith(this._prefix);
  }

  public runCommand(content: string): string | void {
    if (!this.hasPrefix(content))
      return;
    const [command, ...args] = content.substr(this._prefix.length);
    return {
      "ping": this.replyWithPong(),
      "date": this.whatDateIsIt(),
    }[command];
  }

  private replyWithPong(): string {
    return "pong";
  }

  private whatDateIsIt(): string {
    return (new Date()).toDateString();
  }
}
```

### Synthetic Objects
Synthetic Objects (SO) are wrappers of Discord objects, such as a `Message`, `Channel`, etc. They offer an interface with improved functionality. Synthetic Objects are designed to be modular, that means they can be replaced with community made interfaces.

SOs are simple injectables that are scoped as `Scope.SYNTHETIC` (more on scopes later). That means they are injectables that can only be injected into plugin methods.

SOs are inspired by [React's synthetic events](https://reactjs.org/docs/events.html). **This feature is still in development and it's only a proof of concept so far. We don't recommend using it unless you know what you are doing or want to contribute to the project.**

Let's take a look at SOs:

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

### Discordial

Finally, to put everything together, you need to instantiate a Discordial and register your plugins:

```ts
import { Discordial } from "discordial";
import { PrefixPlugin } from "./prefix/prefix.plugin"

const token = "your discord bot token";
const discordial = new Discordial(token, {
  plugins: [PrefixPlugin] // <= Register your plugins here.
});
```

If everything went well, the terminal will let you know.