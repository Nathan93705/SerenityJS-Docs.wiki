# What Are Plugins?
Plugins allows modification to the Serenity software while providing a full api to completely interact with the server.

***

## Making A Plugin

1. Make A Folder In The Plugins Directory
2. Make A `package.json` file with the following, and replace the name and description
```json
{
  "development": true,
  "private": true,
  "name": "%plugin-name%",
  "version": "1.0.0",
  "type": "module",
  "description": "%description%",
  "main": "dist/index.js",
  "packageManager": "yarn@4.1.1",
  "license": "MIT",
  "scripts": {
    "build": "tsc"
  },
  "devDependencies": {
    "@types/node": "^20.12.7",
    "ts-node": "^10.9.2",
    "typescript": "^5.4.2"
  },
  "dependencies": {
    "@serenityjs/plugins": "^0.2.1"
  }
}
```
3. Make A `tsconfig.json` and put the following:
```json
{
	"compilerOptions": {
		"declaration": true,
		"outDir": "./dist",
		"target": "ES2022",
		"lib": ["ES2022"],
		"module": "NodeNext",
		"moduleResolution": "NodeNext"
	
	},
	"include": ["src/**/*.ts"]
}
```
4. Make A `src` folder
5. Make An `index.ts` file within the `src` folder
6. Put The Following in the `index.ts`
```ts
import { BasePlugin } from "@serenityjs/plugins";

//    Replace this   V V V V V V   With Your Own Plugin Name
export default class SamplePlugin extends BasePlugin {

	// Fires when the plugin is started.
	public startup(): void {
	}

	// Fires when the plugin is stopped.
	public shutdown(): void {
	}
}
```
7. Start Your Server And Your Done
***
Now This Plugin Doesnt Have Any Functionality Yet, Its Just The Bare Bones. If You Want A Refrence Look At The [Sample Plugin](https://github.com/SerenityJS/sample-plugin)