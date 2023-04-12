Technical docs are a high visibility way to connect with our users. Consistent, accurate, and error-free docs build trust. 

In general, we use the [Google developer documentation style guide](https://developers.google.com/style) and document the exceptions here.

Our product development cycle includes creating, updating, and maintaining content for each feature and update. Contributions are welcome and appreciated.

For guidance not on this page, refer to these style guides:

- [Google Developer Documentation Style Guide](https://developers.google.com/style)
- [Microsoft Style Guide](https://learn.microsoft.com/en-us/style-guide/welcome/)

## Terminology

To ensure consistency in the documentation, be sure to follow the preferred usage of common terms. See the [Word List](word-list).

## Highlights

This list covers important points. For more information about topics on the page, follow the links. As always, please ask if you have questions.

### Tone and Content

- [Be conversational and friendly](https://developers.google.com/style/tone) without being frivolous.
- [Don't pre-announce anything](https://developers.google.com/style/future) in documentation.
- In general, use [present tense](https://developers.google.com/style/tense) rather than future tense; in particular, try to avoid using will where possible.
- [Use short descriptive link text](https://developers.google.com/style/link-text) that helps provide context for the material that you're linking to.
- Write [timeless documentation](https://developers.google.com/style/timeless-documentation) that avoids words and phrases that anchor the documentation to a point in time or assume knowledge of prior or future products and features. 
  Words to avoid: _now_, _new_, _soon_, _not yet_, _latest_, _future_, and _currently_.

### Language and Grammar

- [Write for a global audience](https://developers.google.com/style/translation).
- [Use second person](https://developers.google.com/style/person): "you" rather than "we."
- [Use active voice](https://developers.google.com/style/voice): make clear who's performing the action.
- [Use standard American spelling](https://developers.google.com/style/spelling) and punctuation.
- [Use serial commas](https://developers.google.com/style/commas-serial).

### Syntax Conventions

- [Put UI elements in bold](https://developers.google.com/style/ui-elements).
- Enclose methods and functions in single tick marks and include the parentheses. For example, `init()` method, `add()` method.
- Make sure that the spelling of a class name matches the spelling in the code, with capital letters and no spaces. For example, `accountUpdate: AccountUpdate;` where `accountUpdate` is for the JavaScript code and `AccountUpdate` is the class in SnarkyJS that represents account updates instructions for the Mina network.

#### Sidebar Capitalization

- Use Title Case `Protocol Architecture`
- Use sentence case for tasks and phrases--for example, `How to use a zkApp`, `Install a wallet`

Tip: Use a [Title Capitalization](https://titlecapitalize.com/) tool.

## Callouts

Use this [Callout syntax](https://docusaurus.io/docs/markdown-features/admonitions). 

You can update the callout headline, but not the callout icon.

* **Danger** Use for security warnings. For example, where failure to take x action can result in a security vulnerability (for example, loss of funds or XSS attack). For example, "Always validate user-provided data to prevent XSS attacks." 

    ![danger](https://i.ibb.co/PMtTgXb/Screen-Shot-2021-10-04-at-6-22-43-PM.png)
  
* **Caution** Do not use.

    ![caution](https://i.ibb.co/2Fwv7jN/Screen-Shot-2021-10-04-at-6-22-50-PM.png)

* **Info** Use for limitations and "must know" information.
  
    ![info](https://i.ibb.co/7zY6prk/Screen-Shot-2021-10-04-at-6-22-58-PM.png)

* **Note** Use for general and "nice to know" information.
  
    ![note](https://i.ibb.co/HHBDvZJ/Screen-Shot-2021-10-18-at-11-15-15-AM.png)

* **Tip** Do not use, mostly because of the green color.

    ![tip](https://i.ibb.co/XkfWCNc/Screen-Shot-2021-10-04-at-6-23-09-PM.png)

### Graphics

- Graphics are created using an iPad, stylus, and Procreate. 
- By convention, images are stored in the `static/img` folder. 

## Units of measurement

Use a non-breaking space between the number and the unit of measurement. For example, **128 GB**. Use standard unit of measure abbreviations. Follow [the Microsoft style guidelines](https://learn.microsoft.com/en-us/style-guide/a-z-word-list-term-collections/term-collections/bits-bytes-terms).
