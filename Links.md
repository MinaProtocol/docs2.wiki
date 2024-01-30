# Links

Use short [descriptive link text](https://developers.google.com/style/link-text) that helps provide context for the material that you're linking to. 

Tip: Do not use "here" as link text.

## Links to external URLs

For example, follow these examples that link to external URLs:

- The zkApp CLI makes it easy to follow recommended best practices by providing project scaffolding, including dependencies such as o1js, a test framework [Jest](https://jestjs.io/), code auto-formatting [Prettier](https://prettier.io/
), linting [ES Lint](https://eslint.org/), and more.

## Syntax for linking to other doc pages

You can link to specific headings on the same or different page and link to other doc pages.

## Links to internal URLs

Markdown links work in different ways on our docs site. Although you can use a relative path, the preferred syntax is to use the file path after the base docs site URL, which simplifies maintenance.

### For links to other headings on the same docs page:

1. If your doc is not yet published, you can still form links. See [How to see your local doc updates during development](https://github.com/o1-labs/docs2/blob/main/README.md#how-to-see-your-local-doc-updates-during-development) for steps to build the docs locally so you can test the doc build and see local updates before you push changes to GitHub.

2. Local doc builds resolve to http://localhost:3000/.  

For example, a local doc build URL for a specific heading on a page is http://localhost:3000/zkapps/how-zkapps-work#prover-function-and-verification-key. 

2. To form the link syntax, copy the link link URL after http://localhost:3000/.

### For internal links to other pages on the docs site:

1. Select the heading on the docs page to display the direct link in the web browser address bar. 

2. Copy the link after https://docs.minaprotocol.com/.

These examples use the shortened internal URL for linking to other doc pages:

- See [how zkApps work](/zkapps/how-zkapps-work), [how to write a zkApp](/zkapps/how-to-write-a-zkapp), and [zkApps for Ethereum Developers](/zkapps/zkapps-for-ethereum-developers)
Syntax for linking to headings within a doc page:

- See [Install Mina zkApp CLI](/zkapps/how-to-write-a-zkapp#install-mina-zkapp-cli)
Syntax for linking to GitHub directories and files:

## GitHub

For links from files in the /docs2 repo to files in the /docs2 repo, you can use the shortened file path after the base docs site URL:

- Use tree for directories: [examples/zkapps/06-offchain-storage/contracts](https://github.com/o1-labs/docs2/tree/main/examples/zkapps/06-offchain-storage/offchain-storage-zkapp/contracts)

- Use blob for files: [src/main.ts](https://github.com/o1-labs/docs2/blob/main/examples/zkapps/06-offchain-storage/offchain-storage-zkapp/contracts/src/main.ts)

## Links in README files

README files are an exception to using a shortened file path after the base docs site URL.

Because README files populate the npm package, you must use full, absolute links so that the links work on npm. 

For example, the [o1js README](https://github.com/o1-labs/o1js/blob/main/README.md) uses absolute links so that the links on the [o1js npm package](https://www.npmjs.com/package/o1js) resolve correctly.