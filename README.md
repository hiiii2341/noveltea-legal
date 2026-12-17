# noveltea-legal

Public Home, Support, Privacy Policy, and Terms of Use pages for the Brief Me iOS app (formerly NovelTea)
(SIER Technologies Inc.), served by GitHub Pages at https://thenoveltea.com (domain at Namecheap; `CNAME` file sets it). Layout follows dailydove.app's
pages, recoloured to the NovelTea brand.

| Page | File | URL path |
|---|---|---|
| Home | `index.html` | `/` |
| Support (App Store Connect "Support URL") | `support.html` | `/support` |
| Privacy Policy | `privacy.html` | `/privacy` |
| Terms of Use | `terms.html` | `/terms` |

Styles: `briefme.css` (Brief Me brand; `shared.css` is the old NovelTea stylesheet, no longer linked). Icons: `assets/` (made from the book-and-tea logo).

Edit the HTML, commit to `main`, and GitHub Pages redeploys in about a minute.
When a policy's text changes, bump its "last revised" date at the top and bottom.

After editing `briefme.css`, bump the `?v=N` on its `<link>` in all four pages so browsers drop the cached copy.
