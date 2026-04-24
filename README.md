# bearded-ai-guy-assets

Public assets for [The Bearded AI Guy](https://medium.com/@cxbxmxcx) Medium articles — served via jsDelivr CDN for inline image hosting.

## Layout

```
gifs/
  day01/
  day02/
  ...
  day07/
```

Each day directory contains the looping demo GIFs for the corresponding article in the "Learn AI Filmmaking with Seedance 2.0" 7-part series.

## URL pattern (jsDelivr)

```
https://cdn.jsdelivr.net/gh/cxbxmxcx/bearded-ai-guy-assets@main/gifs/dayNN/<name>.gif
```

Example:

```
https://cdn.jsdelivr.net/gh/cxbxmxcx/bearded-ai-guy-assets@main/gifs/day02/elena_pro.gif
```

jsDelivr caches aggressively and serves from edge locations worldwide, bypassing GitHub's rate-limiting concerns.
