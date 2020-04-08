# How to Generate SDK Documentation

To generate automated documentation for the SDK, you can choose from the following `yarn` commands:

- **`yarn docs`**: Generates the documentation in HTML. Easy on the eyes, mostly useful for local development. `open docs/index.html` to preview.
- **`yarn docs:md`**: Generates the documentation in Markdown. We use this format to update the `comit.network` website.

After you run either command, a `docs\` directory is generated which contains the generated files (either `html` or `md`.)

## Updating the Website Documentation

To update the website, you should use [`yarn run build:sdk`](https://github.com/comit-network/comit.network/blob/master/package.json#L10) in the [`comit.network` repo](https://github.com/comit-network/comit.network). 

The `yarn run docs:md` command generates the automated markdown documentation, but the website needs to process the files before it's ready for publishing. The `yarn run build:sdk` command does this processing in a single step. You can then commit and push the generated changes, which will be automatically published once it's merged to `master`.