# baobab.faa.zone

Public terminal for the Baobab Security Network.

The live page is [public/index.html](public/index.html). It keeps the trunk figures from vs111.111 (7,102 live brands, 7,038 nodes, a 9-second pulse) and adds a working command terminal:

- `help`, `status`, `sectors`, `vaultmesh`, `brands`, `treaty`, `signal`, `pulse`, `lattice`, `about`
- `code <request>` drafts a component on the page. It does not call a remote model.
- Tab completion and command history
- `omnigrid` opens https://faa.zone

`GET /api/status` still returns the trunk pulse. The page reads it when the API is deployed beside the static file.

Fruitful Holdings. Change the seed.
