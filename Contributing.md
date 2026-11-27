# Contributing

Have a useful sub-route or a bang to share? Contributions are welcome.

## Suggest a sub-route

Use the [sub-route suggestion form](https://github.com/ferdinankurnian/cuzbangs/issues/new?template=subroute.yml) to describe the parent bang, child trigger, destination URLs, and an example. If you are ready to edit the data, open a pull request instead. Sub-routes live in cuzbangs because they are a feature of this project.

## Suggest a bang

For a bang useful to lots of people, send a pull request to [Kagi's bangs repository](https://github.com/kagisearch/bangs). cuzbangs uses Kagi's shared catalog, so accepted bangs arrive here when the catalog is updated.

For a bang specific to cuzbangs, or one that does not fit Kagi's catalog, use the [bang suggestion form](https://github.com/ferdinankurnian/cuzbangs/issues/new?template=bang.yml) and explain why it belongs in the shared cuzbangs catalog. For a personal shortcut, add it under **Settings → My Bangs** instead.

## Open a pull request

Data contributions go in `public/data/cuzbangs.jsonc`. Run `bun run validate-bangs` before submitting. No issue is required before a pull request.

Read the repository's [contribution guide](https://github.com/ferdinankurnian/cuzbangs/blob/main/CONTRIBUTING.md) for the data fields, review criteria, and examples.
