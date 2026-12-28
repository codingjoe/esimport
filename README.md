<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./images/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./images/logo-light.svg">
    <img alt="esimport: Blazing fast ESM compiler and importmap generator" src="./images/logo-light.svg">
  </picture>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://web-platform-dx.github.io/assets/img/baseline-newly-word-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://web-platform-dx.github.io/assets/img/baseline-newly-word.svg">
  <img alt="Baseline: Newly available" src="https://web-platform-dx.github.io/assets/img/baseline-newly-word.svg" height="32" align="right">
</picture>

## Sponsors

[![Sponsors](https://django.the-box.sh/sponsors/codingjoe/esimport.svg)](https://github.com/sponsors/codingjoe)

## Why

ESM is the future. _No bundling, no bullsh\*t._

**esimport** is fast 🔥, simpel 🧃, secure 🏴‍☠️, and backwards compatible ☎️.

<details>
<summary>Comparison <em>esimport</em> vs <em>esh.sh</em> vs <em>jsDelivr</em></summary>

|                                 | esimport | esm.sh | jsDelivr |
| ------------------------------- | -------- | ------ | -------- |
| private package support         | ✅       | ❌     | ❌       |
| offline development             | ✅       | ⚠️     | ❌       |
| dependabot support              | ✅       | ❌     | ❌       |
| integrity support               | ✅       | ❌     | ❌       |
| supply chain attacks protection | ✅       | ❌     | ❌       |
| highly efficient client caching | ✅       | ✅     | ✅       |

</details>

## Usage

```bash
# esimport <package-root> <output-dir> [--watch,--serve,--path-prefix,--verbose,--treeshake,--help]
npx esimport . ./public/static/  --serve
```

That's it!

### Treeshaking

By default, esimport bundles every entry point into the import map. Pass
`--treeshake` to drop [package entry points](https://nodejs.org/api/packages.html#package-entry-points)
that are not reachable from the project's own entry points, keeping the
outputs that the project imports and removing the rest.

### Output

Let's assume we have a project with [Lit] and a custom component
defined via `imports`. After running `esimport` we have the following output:

```bash
# the folder containing browser ready ESM files
$ tree -d out
out
├── src
└── node_modules
    ├── lit
    │   ├── decorators
    │   └── directives
```

```bash
# a fully resolved importmap with sha256, sha384, and sha512 hashes
$ jq '.' out/importmap.json
{
  "imports": {
    "#js/components/myWidget": "src/js/components/myWidget-KWLRK5KY.js",
    "lit": "node_modules/lit/index-W3JFEEGS.js",
    "lit/async-directive.js": "node_modules/lit/async-directive-C4RAQ6VS.js",
    "lit/decorators.js": "node_modules/lit/decorators-RLPUYE5L.js",
    // …
  },
  "integrity": {
    "src/js/components/myWidget-KWLRK5KY.js": "sha256-… sha384-… sha512-…",
    "node_modules/lit/index-W3JFEEGS.js": "sha256-… sha384-… sha512-…",
    "node_modules/lit/async-directive-C4RAQ6VS.js": "sha256-… sha384-… sha512-…",
    "node_modules/lit/decorators-RLPUYE5L.js": "sha256-… sha384-… sha512-…",
    // …
  }
}
```

[lit]: https://lit.dev/
