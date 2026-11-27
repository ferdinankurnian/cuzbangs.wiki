# Custom bangs

Add a shortcut for a search you use often. Custom bangs are saved in your browser and can override a store bang when they use the same trigger.

## Create one in the app

1. Open **Settings → My Bangs**.
2. Choose **Create your first bang** (or the add button if you already have bangs).
3. Add one or more triggers, then enter a search URL.
4. Put `%s` or `{{{s}}}` in the URL where the search query belongs.
5. Choose **Create this bang** and try it from the address bar.

Example search URL:

```text
https://github.com/search?q=%s&type=repositories
```

You can add sub-routes to a custom bang in its editor too.

## Import and export

Use the configuration tools in settings to export your setup or import it into another browser. Your saved bangs are local to the browser until you export them.

## Add a shared bang or sub-route

Personal bangs are only in your browser. To suggest an entry for the shared catalog, see [Contributing](Contributing).

For the full JSON format, merge rules, and validator, see the [`custom-bangs.md` guide in the repository](https://github.com/ferdinankurnian/cuzbangs/blob/main/docs/custom-bangs.md).
