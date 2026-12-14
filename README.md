# Exasure.ai: responsive build with technical SEO

This is a submission for the Exavalu Web Developer assessment. It rebuilds the supplied Exasure design (`reference/original-design.html`) as two real pages, using semantic HTML5, Bootstrap 5.3.9, CSS3 and vanilla JavaScript. It also adds technical SEO, accessibility and performance improvements.

| Page | File |
|---|---|
| Homepage | `index.html` |
| Intelligent Document Processing (product page) | `product.html` |

Both pages share the same header, navigation, call-to-action and footer. The design-review switcher from the original sits at the top of each page and moves between them.

## Open it

There is no build step and no server needed. Unzip the folder and open `index.html` in a browser. Every path is relative, and no CDN or web font is requested.

To serve it the way it would run in production, for example to test canonical tags or robots.txt:

```bash
python3 -m http.server 8080   # then visit http://localhost:8080/
```

## Folder structure

```
exasure-assessment/
├── index.html                      Homepage
├── product.html                    Intelligent Document Processing page
├── robots.txt                      Crawl rules + sitemap location (placeholder domain)
├── sitemap.xml                     Both canonical URLs (placeholder domain)
├── assets/
│   ├── css/
│   │   ├── bootstrap.custom.min.css   Bootstrap 5.3.9 subset (compiled + purged)
│   │   ├── style.css                  Exasure brand + component styles (source)
│   │   ├── responsive.css             Breakpoint refinements (source)
│   │   └── site.min.css               style.css + responsive.css, minified (loaded by the pages)
│   ├── js/
│   │   ├── bootstrap.custom.min.js    Bootstrap Collapse + Dropdown only (with Popper)
│   │   └── main.js                    Small page behaviour (mobile menu closing)
│   └── images/
│       └── exasure-mark.svg           Logo mark (also the favicon)
├── build/                          Sources for the compiled Bootstrap/CSS files
├── qa/                             Automated tests, screenshots and results
├── reference/original-design.html  The supplied design, unchanged
├── package.json                    Dev tooling only (build + tests)
├── README.md
├── TECHNICAL-DOCUMENTATION.md      Implementation, improvements, tests, recommendations
└── TESTING-REPORT.md               Passed / failed / pending results
```

## Rebuild and re-test (optional)

You only need these if you change a source file. The tests use an installed Google Chrome; if it isn't in the default location, set `CHROME_PATH`.

```bash
npm install
npm run build        # Bootstrap subset + site.min.css
npm test             # 101 automated checks: SEO, structure, links, interactions
npm run validate     # HTML validation (html-validate)
npm run parity       # every text string of the original design is present
npm run screenshots  # full-page screenshots at 375/390/768/1024/1366/1440 px
```

## Before going live

The production domain hasn't been confirmed, so `https://exasure.example` (a reserved example domain) is used as a placeholder everywhere. Search the project for `PLACEHOLDER` to find every item that needs marketing input. The full list is in `TECHNICAL-DOCUMENTATION.md` §15.
