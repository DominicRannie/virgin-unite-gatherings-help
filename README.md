# Gathering Project Management Help

The help site for the Virgin Unite Gathering Project Management base in Airtable. Pages are plain markdown in `docs/`; the site is built with MkDocs Material and published to GitHub Pages.

## Where things are

| Path | What it is |
|------|------------|
| `mkdocs.yml` | Site settings and the navigation. One line per page under `nav:`. |
| `docs/` | The pages, one folder per section. |
| `docs/assets/` | Screenshots. |
| `docs/stylesheets/extra.css` | Small style additions. |
| `NEEDED-BEFORE-LAUNCH.md` | What is left to do before the site is shared with staff. |

## Change a page

1. Open the page's `.md` file under `docs/`.
2. Edit the text. Keep sentences short, write to "you", and give an example for each new idea.
3. Change the `last_updated` date at the top and the "Last updated" line at the bottom.
4. Commit the change. The site rebuilds and republishes by itself within a few minutes.

## Add a page

1. Create a new `.md` file in the right section folder. Copy the top block from a neighbouring page and change the title and description.
2. Add one line for it under `nav:` in `mkdocs.yml`. A page that is not in the navigation fails the build.
3. Link to it from at least one related page.

## Turn a "Coming soon" page into a live page

1. Remove the `!!! info "Coming soon"` block at the top of the page.
2. Rewrite the page as a task page: what to do, with an example.
3. Delete the `status: coming-soon` line from the top block. That removes the marker next to the page in the navigation.
4. Move its line in `mkdocs.yml` from the Coming soon section to the section it belongs in, and move the file to match.
5. Remove its row from `docs/coming-soon/index.md`.
6. Update any page that links to it.

## Add a screenshot

Save the image in `docs/assets/`, then add it to the page with a one-line caption:

```markdown
<figure markdown="span">
  ![The Gatherings page with the Upcoming tab open](../assets/gatherings-upcoming.png)
  <figcaption>The Gatherings page with the Upcoming tab open. Events are grouped by year and coloured by status.</figcaption>
</figure>
```

Every image needs a caption that says what it shows. To replace an image, save the new one under the same file name. Check an image for names and figures that should not be public before committing it: the repository and its history are public.

## Preview on your own computer

```bash
pip install -r requirements.txt
mkdocs serve
```

Then open <http://127.0.0.1:8000>. Before committing a larger change, run `mkdocs build --strict`. It fails on a broken link instead of publishing one.

## When the base changes

A change to a form, a tab, a status list, a rating rule or an automation must be mirrored in the page that describes it. The pages most tied to the base are listed in `NEEDED-BEFORE-LAUNCH.md` under "Statements tied to the base".
