# Using bangs

## Search a site

Write the bang prefix, a trigger, and your query:

```text
!trigger search terms
```

For example, `!yt lo-fi mix` searches YouTube. Bangs come with the Kagi catalog, so you can use thousands of triggers without adding them yourself.

## Use aliases

Some bangs have more than one trigger. Open the [store](https://cuzbangs.iydheko.dev/store) to search for a bang and see its aliases and details.

## Open a sub-route

A sub-route sends you to a specific area within a site's bang. Put a slash between the parent and child triggers:

```text
!gh/repo cuzbangs
```

This opens GitHub repository search for `cuzbangs`. A sub-route can also open its base page without a query. Sub-routes only work under their parent bang; they are not global triggers.

## Choose a default search engine

If you type a query without a bang, cuzbangs sends it to your selected default search engine. Change that preference in **Settings → Configs**.

## Change the bang prefix

The default prefix is `!`. You can choose `@`, `#`, `$`, or `.` under **Settings → Configs**. Your triggers stay the same; use the prefix you selected.
