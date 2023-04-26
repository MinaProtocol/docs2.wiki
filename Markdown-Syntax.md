The docs are written in Markdown `.mdx` files. 

## Callouts

Use this [Callout syntax](https://docusaurus.io/docs/markdown-features/admonitions). 

You can update the callout headline, but not the callout icon.

* **Danger** Use for security warnings. For example, where failure to take an action can result in a security vulnerability (for example, loss of funds or XSS attack). For example, "Always validate user-provided data to prevent XSS attacks." 

    ![danger](https://i.ibb.co/PMtTgXb/Screen-Shot-2021-10-04-at-6-22-43-PM.png)
  
* **Info** Use for limitations and "must know" information.
  
    ![info](https://i.ibb.co/7zY6prk/Screen-Shot-2021-10-04-at-6-22-58-PM.png)

* **Note** Use for general and "nice to know" information.
  
    ![note](https://i.ibb.co/HHBDvZJ/Screen-Shot-2021-10-18-at-11-15-15-AM.png)

* **Tip** Do not use, mostly because of the green color.

    ![tip](https://i.ibb.co/XkfWCNc/Screen-Shot-2021-10-04-at-6-23-09-PM.png)

* **Caution** Do not use.

    ![caution](https://i.ibb.co/2Fwv7jN/Screen-Shot-2021-10-04-at-6-22-50-PM.png)

## Markdown and JavaScript

The built-in Docusaurus support renders the JSX in Markdown `.mdx. files as React components. 

## Code Blocks

- Code blocks use syntax highlighting for the language as defined in the code fence.
- Type `$` at the beginning of the command line. 
- Introduce the command, add the command in a code fence, introduce the results, then add the expected output. 

For example:

`
```sh
`$ npm run build && node build/src/main.js`
```
`

`The expected output is:`

````sh`
`> 01-hello-world@0.1.0 build`
`> tsc`

`SnarkyJS loaded`
`state after init: 3`
`Shutting down`
```
`



The copy-to-clipboard hover action strips the command line prompt. 