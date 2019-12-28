### Installation
```bash
$ npm install discordial
```

### Environment Setup

To start using Discordial, you will have to set up your environment to use Typescript and allow decorators in your `tsconfig` file. So let's get started.

First, start your npm package and typescript config by typing on your terminal.
```bash
$ npm init
$ tsc --init
```

Now let's configure the `tsconfig` file. Allow decorators by setting the following options to `true`. Also, set your output directory and set `include` to contain your source folder:
```json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "outDir": "./dist"
  },
  "include": ["src"]
}
```

Now let's add the script commands. Open your `package.json`.
```json
{
  "scripts": {
    "watch": "tsc -p tsconfig.json -w",
    "build": "tsc -p tsconfig.json",
    "start": "node dist/index.js"
  }
}
```

Now you can download discordial from NPM.
```bash
$ npm install discordial
```

### Usage

Import `Discordial` from the `discordial` package and start the bot by creating an instance and passing your bot token that can be found on the [Discord Developer Portal](https://discordapp.com/developers/applications/).
```ts
import { Discordial } from "discordial";

const token = "your discord bot token";
const discordial = new Discordial(token);
```