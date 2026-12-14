# sazalabs.com

The company website of SaZaLabs: a static site with no build step, no
JavaScript, no cookies and no external resources. GitHub Pages serves it
from the root of the `main` branch.

## Pages

| Path | File | Language | Content |
|---|---|---|---|
| `/` | `index.html` | English | AI-assisted solution development (offer, rules and regulation, track record), IntelliBrief, about, contact |
| `/de/` | `de/index.html` | German | The same content in German |
| `/intellibrief/` | `intellibrief/index.html` | English | IntelliBrief product page: features with screenshots, principles, article series, beta links |
| `/de/intellibrief/` | `de/intellibrief/index.html` | German | The same product page in German |
| `/impressum.html` | `impressum.html` | German | Legal notice (§ 5 DDG) |
| `/datenschutz.html` | `datenschutz.html` | German, English summary | Privacy policy of the website |

Shared files: `style.css` (responsive cobalt-and-paper design with automatic
light/dark appearances), `favicon.png` (the sailboat icon; `favicon.svg` keeps the
old icon URL working with the same artwork), `CNAME` (the custom domain for GitHub
Pages), `img/` (local home-page artwork) and `.nojekyll` (serve files without
Jekyll processing). The header uses `img/sazalabs-sailboat.png`; the illustrated
founder portrait is `img/saeid-illustrated.webp`. The supplied photograph and
reference templates are not published.

## Design (14 December 2026)

The home pages use an editorial three-panel hero: introduction, illustrated
founder, and IntelliBrief. A compact studio strip leads into numbered sections,
native expandable service descriptions, engineering practice, product imagery,
principles, background and contact. All previous home-page paragraphs remain;
the duplicate services anchor has been corrected. The product and legal pages
share the typography, navigation, responsive paper canvas and logo. Legal body
text is unchanged.

The site remains plain HTML/CSS: no JavaScript, build tooling, trackers, external
fonts or contact-form service. `<details>` works with touch and keyboard without
scripts. There are skip links, visible focus states, responsive layouts, dark
mode and reduced-motion handling. English and German versions must stay aligned.
See [design notes and the portrait-generation prompt](docs/design.md).

Before publishing, preview `/`, `/de/`, both product pages, the legal notice and
privacy page. Verify section/language links, service/product disclosures, the
mail links, and the two beta links. Check narrow/wide and light/dark layouts and
increased text sizes. The local redesign was checked in isolated Chrome across
30 page/layout combinations (1440 desktop, 390 phone, 820 tablet, desktop dark
and enlarged text), including local links, image loading and no external
resource requests. Safari/Firefox and physical-device visual acceptance remain
manual checks. A local commit does not publish; pushing `main` triggers Pages.

The English and German home pages carry the same content. When one
changes, change the other in the same commit. The same applies to the two
IntelliBrief pages. Their screenshots live in `intellibrief/img/` (JPEG, at
most 1600 px wide) and are shared by both languages.

## Hosting and DNS

- **Hosting:** GitHub Pages, repository `sazarghani/sazalabs-website`,
  branch `main`, folder `/`. HTTPS is enforced; GitHub issues and renews the
  certificate.
- **Domain:** `sazalabs.com`, bought through Microsoft 365. Its DNS is
  managed in the Microsoft 365 admin center under
  Settings → Domains → sazalabs.com → DNS records.

Records for the website:

| Type | Name | Value |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `sazarghani.github.io` |
| TXT | `_github-pages-challenge-sazarghani` | value from GitHub → Settings → Pages → Verified domains |

The TXT record verifies the domain for the GitHub account, so that no other
account can publish a Pages site under it.

The same zone holds the Microsoft 365 mail records (MX, SPF, autodiscover,
DKIM, DMARC). Do not remove them when changing website records.

## Changing the site

Edit the HTML, preview locally, commit and push; Pages republishes within a
minute or two.

```bash
python3 -m http.server 8000      # then open http://127.0.0.1:8000/
git commit -am "website: <what changed>"
git push
```

Keep the site free of cookies, analytics and third-party resources
(fonts, scripts, embedded media). The privacy policy says it has none; adding
one means updating `datenschutz.html` in the same change, and possibly a
consent banner.

## Legal content to keep current

- **Impressum:** update the VAT identification number (USt-IdNr.) once the
  tax office assigns it (currently "Beantragt"); update the address if the
  business address changes.
- **Datenschutz:** the date at the end ("Stand"); the hosting and e-mail
  providers if they change.
- **IntelliBrief privacy policy:** the app stores require a privacy policy
  URL. Publish it here (for example `/intellibrief/privacy.html`) before the
  store submission, and replace section 6 of `datenschutz.html` with a link
  to it.

The legal texts are a careful starting point, not legal advice. Have them
checked when the app launches or the business grows.
