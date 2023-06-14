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

The built-in Docusaurus support renders the JSX in Markdown `.mdx` files as React components. 

## Sidebar

To add docs, change the structure, or move docs in the navigation sidebar on the published docs website, update [sidebars.js](https://github.com/o1-labs/docs2/blob/main/sidebars.js).

In some situations, it makes sense to provide a full title on the page `SnarkyJS Overview` but retain a brief title in the sidebar. 

Frontmatter (preferred method of promoting content other than `title` to top of page)
`title: SnarkyJS FAQ`
`sidebar_label: FAQ`

Existing workaround May 2023 and earlier:
Before Berkely hard fork, the goal was to show the Info (zkApp programmability not on on Mina Mainnet, only deployed to Berkeley Testnet) as the first thing that's shown on the page:
use `hide_title: true` and rely on the `# Heading1` for the title

Without `hide_title: true`, the title is shown first with the Info box below it. 

In this case, the Markdown frontmatter defines the title for the sidebar and hides it on the page:

```
---
title: SnarkyJS Overview
hide_title: true
---
```

The first heading 1 in the content defines the sidebar text:

`# Overview`

## Code Blocks

- Code blocks use syntax highlighting for the language as defined in the code fence. For TypeScript-specific code fences in tutorials, see [Tutorial Runner](tutorial-runner).
- Type `$` at the beginning of the command line. On the published doc, the prompt is stripped by the copy-to-clipboard action. 

- Introduce the command and then add the command in a code fence:

  <img width="304" alt="image" src="https://user-images.githubusercontent.com/10067215/234672565-a4d202ac-cdac-452b-abf3-87e5185a2216.png">

- To include the expected output of a command, add an introduction to the results, and then add the expected output in another code fence:

  <img width="300" alt="image" src="https://user-images.githubusercontent.com/10067215/234673074-51406db0-1a61-4816-9de3-ba476799afd8.png">

## Adding videos in docs

The ResponsiveVideo component improves UX and SEO, provides an optimal viewing experience across different devices, and ensures our embedded YouTube videos scale properly and maintain a mobile-friendly interface. 

Easiest is to look at working models like https://github.com/o1-labs/docs2/blob/main/docs/about-mina/what-are-zero-knowledge-proofs.mdx for the [What are Zero-Knowledge Proofs?](https://docs.minaprotocol.com/about-mina/what-are-zero-knowledge-proofs) page.

1. On a computer, go to the YouTube video you want to embed.

2. Click **Share**. 

3. Click the **Copy** button to copy the link to the video.

4. Add this import statement at the top of the .mdx file:

```
import ResponsiveVideo from '@site/src/components/common/ResponsiveVideo';
```

5. Add the responsive iFrame where you want your video in the doc page:

```
<ResponsiveVideo src="your_embed_link_here" />
```

PR for the ResponsiveVideo component https://github.com/o1-labs/docs2/pull/427/. 

