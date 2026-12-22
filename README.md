# violhex.github.io

Jekyll + Minima 2.5.1, built by GitHub Pages from `main`.

## Sources

Add an entry to `_data/sources.yml`, then in a post:

```liquid
Some claim.{% include cite.html key="ijepa" %}

{% include references.html %}
```

Numbers and the list are generated. A key that doesn't exist shows up in the post as "missing source".

## Images

Put the file in `assets/`, then start the path with a slash and keep the extension:

```markdown
![What it shows](/assets/screenshot.png)
```

`../assets/` doesn't work, because posts are served from `/2026/12/22/`. Each push builds the
site and fails the `site` check under the Actions tab if an image or internal link is missing.
It doesn't stop the post from publishing.

## Spelling and word choice

```powershell
uvx typos -w _posts    # fix known misspellings in place
```

`typos` only knows common misspellings. Vale checks every word against a dictionary and
flags weak phrasing. Both run on each push that touches a post, under the Actions tab, and
as you type in VS Code with the recommended extensions (the Vale one needs the Vale CLI;
run `vale sync` once).

Vale flagging a real name or term? Add it to `.vale/styles/config/vocabularies/Blog/accept.txt`.
