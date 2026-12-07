# act-ii.co.uk

The Act II Limited website: Jekyll, hosted on GitHub Pages, edited with [Pages CMS](https://pagescms.org).

## Editing content

Sign in at <https://app.pagescms.org> with GitHub and open this repository.
Saving there commits to `main`, and GitHub Pages rebuilds the site.

Content lives in `_data/home.yml` and `_data/apps.yml`; the editor fields are defined in `.pages.yml`.

## Running locally

    bundle install
    bundle exec jekyll serve

## Publishing and domain

1. Repository **Settings → Pages**: deploy from branch `main`, folder `/ (root)`.
2. Verify the domain under your GitHub account's **Settings → Pages**.
3. At your DNS provider add:

   | Type  | Name | Value              |
   |-------|------|--------------------|
   | A     | @    | 185.199.108.153    |
   | A     | @    | 185.199.109.153    |
   | A     | @    | 185.199.110.153    |
   | A     | @    | 185.199.111.153    |
   | CNAME | www  | felixng.github.io  |

4. Once the certificate is issued, tick **Enforce HTTPS** in Settings → Pages.

The domain is set in the `CNAME` file and `url` in `_config.yml`.
