# Minsub Kim

Personal site for Minsub Kim, LLM Inference Tech Lead at NAVER Cloud. [appleeji.github.io](https://appleeji.github.io)

## Local development

```sh
export PATH=/opt/homebrew/opt/ruby/bin:$PATH
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve
```

Open <http://localhost:4000/>. To build the site in `_site/`, run `bundle exec jekyll build`.

## Deployment

Push to `main`. GitHub Actions builds the site and publishes it to `gh-pages`. In Settings → Actions → General, give workflows read and write permissions. In Settings → Pages, choose **Deploy from a branch**, then **gh-pages** and **/(root)**.

