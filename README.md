# Infomoup company website

Public company information for INFOMOUP PTE. LTD., Singapore. TuTu product services remain at https://asktutu.ai/.

This repository contains an informational static website. It has no accounts, checkout, forms, analytics, cookies or application backend. The browser loads no third-party scripts, fonts or images.

## Preview

Run `python3 -m http.server 8765 --bind 127.0.0.1` in this directory, then open http://127.0.0.1:8765/.

## Publication

GitHub Pages serves the root of the `main` branch. Changes are published from reviewed commits on `main`. The intended canonical address is https://infomoup.com/.

Before a DNS change, verify domain ownership in the repository owner's GitHub Pages settings and configure the site's custom domain. Preserve email DNS and record the existing website values for rollback. Use the current [GitHub custom domain instructions](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

Keep internal records, credentials, registration documents and user information outside this public repository. Source content, CSS and the text favicon were created for this website. No third-party images or fonts are included.

## Updating

Edit `index.html` and `style.css`, preview at desktop and phone widths, check links and keyboard navigation, then publish the reviewed commit on `main`. A missing page is handled by `404.html`. To restore content, revert the specific content commit, review it, and publish the resulting main commit. DNS rollback is managed separately.
