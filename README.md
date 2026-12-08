# personal website

Built on the [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes) Jekyll theme, loaded with `remote_theme` in `_config.yml`, so GitHub Pages builds it with no extra setup.

| To change | Edit |
|---|---|
| Name, bio, social links | `_config.yml` → `author` |
| Page content (about me, mathematical writing, projects) | `index.md` |
| Colors and styles | `assets/css/main.scss` |

Preview locally (needs Ruby):

```bash
bundle install
bundle exec jekyll serve   # → http://localhost:4000/
```
