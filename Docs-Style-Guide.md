# Docs Style Guide

Technical docs are a way to connect with our users. Consistent, accurate, and error-free docs build trust. 

In general, we use the [Google developer documentation style guide](https://developers.google.com/style) and document the exceptions here.

Our product development cycle includes creating, updating, and maintaining content. Contributions are welcome and appreciated.

For guidance not on this page, refer to these style guides:

- [Google Developer Documentation Style Guide](https://developers.google.com/style)
- [Microsoft Style Guide](https://learn.microsoft.com/en-us/style-guide/welcome/)

## Terminology

To ensure consistency in the documentation, be sure to follow the preferred usage of common terms. See the [Word List](word-list.md).

## Sidebar Capitalization

- Use Title Case `Protocol Architecture`
- Use sentence case for tasks and phrases--for example, `How to use a zkApp`, `Install a wallet`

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

Graphics are created using an iPad, stylus, and Procreate. By convention, images are stored in the `static/img` folder. 

## Units of measurement

Use a space between the number and the unit of measurement. For example, **128 GB**.

Use standard unit of measure abbreviations:

- B bytes
- kB kilobyte
- KiB kibibytes
- MB megabyte
- MiB mebibyte
- GB gigabyte
- GiB Gibibyte
- TB Terabyte
- TiB tebibyte

### Unit of Measure	Bytes

Kilobyte (kB)	1,000¹ = 1,000
Megabyte (MB)	1,000² = 1,000,000
Gigabyte (GB)	1,000³ = 1,000,000,000
Terabyte (TB)	1,000⁴ = 1,000,000,000,000
Petabyte (PB)	1,000⁵ = 1,000,000,000,000,000

### Unit of Measure	Bytes

Kibibyte (KiB)	1,024¹ = 1,024
Mebibyte (MiB)	1,024² = 1,048,576
Gibibyte (GiB)	1,024³ = 1,073,741,824
Tebibyte (TiB)	1,024⁴ = 1,099,511,627,776
Pebibyte (PiB)	1,024⁵ = 1,125,899,906,842,620

For other guidance on units of measure, follow [the Microsoft style guidelines](https://learn.microsoft.com/en-us/style-guide/a-z-word-list-term-collections/term-collections/bits-bytes-terms).
