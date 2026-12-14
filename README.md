# Workshop website template (GitHub Pages + one data file)

All the content (name, dates, topics, program, people, links) lives in **one plain-text file: `_data/workshop.yml`**.
Edit it on GitHub, commit, and the site rebuilds itself in about a minute. You never have to touch HTML.

```
_data/workshop.yml   ← edit this
index.html           page layout (reads the data file)
assets/style.css     styles
_config.yml          site settings (leave as is)
```

## Put it online (about 5 minutes)

1. Create a new **public** repository on GitHub, e.g. `rei2027`.
2. Upload all the files, keeping the folders (`_data/`, `assets/`). The easiest way is to drag the unzipped folder's *contents* onto the repo's **Add file → Upload files** page.
3. Go to **Settings → Pages**. Set **Source: Deploy from a branch**, **Branch: `main`**, folder **`/ (root)`**, and click **Save**.
4. After a minute or two the site is at `https://<your-username>.github.io/<repo-name>/`.

GitHub Pages runs Jekyll automatically, so there's nothing to install.

## Updating content

Open `_data/workshop.yml` on GitHub, click the pencil icon, edit, then **Commit changes**. The **Actions** tab shows the rebuild; when it turns green, refresh the site.

A few rules for the data file (YAML):
- Indent with **2 spaces**, never tabs.
- Wrap text that contains a colon `:` in `"double quotes"`.
- To add a person, topic or date, copy an existing item (the whole block starting with `- `) and change it.
- To hide a section, delete it or set it to an empty list `[]`. Its menu link disappears too.
- Longer text fields (`about`, `venue`, submission text, abstracts) accept Markdown: `**bold**`, `*italic*`, `[link](https://...)`.
- Dates in the **Important dates** list use `YYYY-MM-DD`. Past ones are crossed out on the site automatically.

If a commit breaks the build (usually a tab or a missing quote), the Actions tab shows a red ✗ with the line number, and the old version of the site stays up until you fix it.

## Photos and images

Create an `assets/` folder entry such as `assets/ribeiro.jpg` (upload it to the repo), then set `photo: "assets/ribeiro.jpg"` for that person. Without a photo, the site shows their initials. Same idea for `banner_image` in the hero.

## Preview on your own computer (optional)

```
gem install bundler jekyll
jekyll serve
```
Then open http://localhost:4000.

## Notes

- Check the parent conference's rules before adding the IEEE logo; IEEE has brand guidelines for its use.
- For next year: copy the repo (or a `2027/` folder) and edit the new data file.
