# siwonyun.github.io

Source of [siwonyun.github.io](https://siwonyun.github.io): CV, education, BCSC notes and photos.
Built with Jekyll. Pushing to `main` publishes it.

## Writing

Write and preview a page in the [editor](https://siwonyun.github.io/editor/)
([repo](https://github.com/siwonyun/editor)), then commit the downloaded `.md` here. The style guide is
in its `example…` menu.

The editor reads `assets/css/`, `assets/js/site.js` and `assets/site-index.json` from this site, so
renaming them breaks its preview.

## Local preview

```sh
./serve-site.sh
```

Then open <http://localhost:4000>. Needs Homebrew's Ruby (`brew install ruby`).

## Photos

```sh
python3 shrink-images.py --replace photo.png
```

Writes a web-sized `.webp` and deletes the original; leave out `--replace` to keep it. Needs Pillow.
