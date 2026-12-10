# musicblog

The Jekyll site lives in `music-blog/`; run `bundle install` and `bundle exec jekyll serve` from there.

## How to

- **Add a blog post:** create `music-blog/_posts/YYYY-MM-DD-title.md` with front matter (`layout: design-post`, `title`, `date`, `tags`), and for any new tag add `music-blog/_my_tags/<tag>.md` with `slug` and `name`.
- **Add a page to the header:** create `music-blog/<name>.md` with `layout: page`, `title` and `permalink: /<name>`, then add `Label: /<name>` under `links:` in `music-blog/_config.yml` and restart the server.
