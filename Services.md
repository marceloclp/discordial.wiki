Services are classes decorated with the `@Injectable()` decorator. They can be injected into plugins or other services to further increase functionality or to decrease the complexity of a feature by separating concerns.

### Scopes
Services can either be **singletons** or **transient**.

A singleton service will only be instantiated once, and any plugin or service that makes use of it, will share the same instance.

A transient service will be instantiated every time it is injected into another plugin or service.

The scope of an injectable can be defined by providing a `InjectableOptions` object to the `@Injectable()` decorator, like this:

```ts
import { Injectable, Scope } from "discordial";

@Injectable({ scope: Scope.TRANSIENT })
export class TransientService {}

@Injectable() // -> it defaults to singleton if no scope is provided.
export class SingletonService {}
```

There is still a third scope option, which is the synthetic, but this is a WIP feature, and should be avoided unless you know what you are doing or wants to help with development.