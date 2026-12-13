# mechinfer-infra

The MechInfer Infra page, served at **infra.mechinfer.com** by GitHub Pages
from this repository's `main` branch, root folder.

This site is deliberately separate from mechinfer.com: no cross-links, and no
claim of a division structure, until the two are brought under one parent. It
shares that site's stylesheet, mark and section furniture so the two already
look like one family when that happens.

Infra: DCIM intelligence for AI infrastructure, inferred from the data a facility
intelligence for AI infrastructure, inferred from the data a facility
already collects.

- `index.html` — the page. It reuses the stylesheet, header and mark of
  mechinfer.com (`wfaglobal/mechinfer-site`) so the two read as one site.
  A change to the shared look belongs in both.
- `CNAME` — `infra.mechinfer.com`. Removing it unsets the custom domain.
- DNS: a CNAME record at GoDaddy, host `infra`, value `wfaglobal.github.io`.

Enquiries go to info@mechinfer.com. There is no form on this page, unlike
mechinfer.com, which posts to Formspree.
