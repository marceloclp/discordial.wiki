### Plugins
Plugins are classes decorated with the `@DiscordialPlugin()` decorator. They are your interface for connecting functionality to discord events.

You must be tired of reading the same thing, so let's get to the specifics of plugins. Plugins can be static, like the ones you've seen before. But they can also be dynamic, adding more flexibility for community-made plugins.

### Dynamic Plugins

Plugins can receive a configuration object and change how they work. First, let's take a look at how to register a dynamic plugin.

```ts
import { Discordial } from "discordial";
import { PrefixPlugin } from "./prefix/prefix.plugin"

const token = "your discord bot token";
const discordial = new Discordial(token, {
  plugins: [
    // A static plugin can be registered by simply passing the class.
    PrefixPlugin,

    // A dynamic plugin can be registered by calling a static method like
    // `register()` which MUST return a DynamicPlugin interface. The method can
    // have any name you want.
    PrefixPlugin.register({ prefix: "#" }),
  ]
});
```

Now let's take a look at a dynamic plugin class.

```ts
import { DiscordialPlugin, DynamicPlugin, Inject } from "discordial";

// It's also recommended that you export a configuration interface.
export interface PrefixPluginConfiguration {
  prefix: string
}

@DiscordialPlugin()
export class PrefixPlugin {
  constructor(
    @Inject(PrefixService) private readonly prefixService: PrefixService,
    // The config object is always injecting as the last parameter.
    config: PrefixPluginConfiguration,
  ) {
    // From here you can do anything you want with the config object.
    // You can properly set up your prefix service for example:
    this.prefixService.setPrefix(config.prefix);

    // Or you could save it as a property:
    this._prefix = config.prefix;
  }

  // Create your register static method which MUST return a DynamicPlugin.
  public static register(config?: PrefixPluginConfiguration): DynamicPlugin {
    return { usePlugin: PrefixPlugin, config };
  }
}
```

This gives community-made plugins more flexibility.