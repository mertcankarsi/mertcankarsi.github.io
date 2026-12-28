# mertcankarsi.github.io

Source of [mrtcn.dev](https://mrtcn.dev). GitHub Pages builds it with Jekyll on every push to `main`.

To write a post, add `_posts/YYYY-MM-DD-some-title.md`:

    ---
    title: "Some title"
    date: 2027-01-01 12:00:00 +0300
    ---
    Text in Markdown.

Strip location data from photos before committing them: `exiftool -all= photo.jpg`

To preview locally: `bundle install && bundle exec jekyll serve`
