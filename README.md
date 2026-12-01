# Resume

My resume in various formats. 

## Generate Updated Resume

> Docker must be installed.

```bash
./generate.sh
```
## Web version

[kalebhawkins.github.io/resume](https://kalebhawkins.github.io/resume/) renders `resume.md` with the same theme as [KryoDocs](https://kalebhawkins.github.io/KryoDocs/). The layout is `_layouts/default.html`. `assets/css/base.css` and `assets/css/theme.css` are copies of the KryoDocs files; resume-only styles are in `assets/css/resume.css`. GitHub Pages rebuilds it on every push to `main`, so editing `resume.md` is enough. Run `generate.sh` as well to refresh the PDF and other HTML styles.
