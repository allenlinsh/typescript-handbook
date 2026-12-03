# TypeScript handbook

A tutorial for learning TypeScript on VSCode. Work through four examples in order. For each one, change a value or a type and predict what the program will print or which line TypeScript will flag.

## Start

Install [Node.js 24](https://nodejs.org/en/download). Open this folder in VS Code, open [00 · Hello World](00-helloworld.ts), then choose **Terminal → New Terminal** and run

```sh
node 00-helloworld.ts
```

The program prints `Hello World`. Change the message, save the file and run it again.

## Examples

| File | Try this |
| --- | --- |
| [00 · Hello World](00-helloworld.ts) | Hover over `message` to see its type. What happens if you assign it a number? |
| [01 · Basic types](01-basic-types.ts) | Find `maybe`. What does TypeScript know about it inside the `typeof maybe === "string"` block? |
| [02 · Interfaces](02-interfaces.ts) | Remove `// @ts-ignore` above `p1.x = 5` and read the error. Which part of `Point` explains it? |
| [03 · Functions](03-functions.ts) | Add `console.log(extraBuildName("Ada"))`. Predict the last name, then run `node 03-functions.ts`. |

Node runs the code. To **check types** for one file, run this from the same terminal

```sh
npm exec --yes --package typescript@5.9.3 -- tsc --noEmit 01-basic-types.ts
```

The first run downloads the compiler. The original example reports three errors. Start with `const aNumber: number = maybe` and read the compiler’s explanation. Change the filename to check another example. Checking one file this way also bypasses the repo’s old `ES3` compiler setting.

## Reading

[The TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) · [Everyday types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html) · [Object types](https://www.typescriptlang.org/docs/handbook/2/objects.html) · [Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html)
