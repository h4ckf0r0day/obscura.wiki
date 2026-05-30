`obscura fetch` loads a URL, runs its JavaScript, and prints the result.

## Load a page

```bash
obscura fetch https://example.com
```

Prints the rendered HTML.

## Run JavaScript with `--eval`

```bash
obscura fetch https://example.com --eval "document.title"
```

```
"Example Domain"
```

Returns JSON:

```bash
obscura fetch https://news.ycombinator.com \
  --eval "Array.from(document.querySelectorAll('.titleline a')).slice(0, 5).map(a => a.textContent)"
```

## Multi-statement eval

`--eval` evaluates one expression. For multiple statements, wrap in an IIFE:

```bash
obscura fetch https://example.com --eval "(function(){
  const links = document.querySelectorAll('a');
  return Array.from(links).map(a => a.href);
})()"
```

A bare block starting with `const` or `let` returns `null` because V8 gives top-level declarations an empty completion value.

## Wait for the right moment

Default is `domcontentloaded`. For SPAs that need JS to finish booting:

```bash
obscura fetch https://my-spa.example --wait-until load --eval "document.title"
```

| Level              | Returns when                                  |
| ------------------ | --------------------------------------------- |
| `domcontentloaded` | HTML parsed, scripts ran (default)            |
| `load`             | All subresources finished                     |
| `networkidle2`     | ≤2 network connections active for 500ms       |
| `networkidle0`     | 0 network connections active for 500ms        |

## Common flags

```
--user-agent "..."        Override the User-Agent
--timeout 30000           Navigation timeout in ms (default 30000)
--proxy http://host:port  Route through a proxy
--stealth                 Stealth client (TLS fingerprint, tracker blocking)
--quiet                   Suppress info logging
```

Full list: [CLI reference](CLI-reference).
