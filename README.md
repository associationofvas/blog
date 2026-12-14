# blog

The Association of Virtual Assistants' blog: 73 posts, from March to September 2019, about becoming a virtual assistant and running a VA business. It's online at https://associationofvas.github.io/blog/, published by GitHub Pages from `main`. It's an archive now: nothing new has been posted since 2019. The association's main site is [associationofvas.github.io](https://github.com/associationofvas/associationofvas.github.io), live at https://associationofvas.github.io/.

## How it's built

A Jekyll site, which GitHub Pages builds on every push to `main`. The posts are in `_posts/`, the page templates in `_layouts/` and `_includes/`, and the settings in `_config.yml`, which sets `baseurl` to `/blog`. Photos are in `assets/img/`. `gulpfile.js` and `package.json` came with the theme and aren't needed.

To preview it on your own computer, install Jekyll and the three plugins the site uses, then run it from this folder and open http://localhost:4000/blog/:

```
gem install jekyll jekyll-sitemap jekyll-paginate jemoji
jekyll serve
```

## Links in the posts

The blog used to be served at associationofvas.com/blog/. That domain has lapsed and now redirects somewhere unrelated, so nothing should link to it.

- Links to other posts go to their page on this blog, written as `{{ site.baseurl }}/<post-name>`.
- Links to the association go to https://associationofvas.github.io/.
- The membership sign-up page has gone, so the "join" links are now plain text.
- Links to websites that no longer exist are plain text too.
