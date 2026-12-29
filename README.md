# my-portfolio

Charlotte Bevan's Portfolio: plain HTML and CSS, with no build step.

## What is where

| File | What it is |
| --- | --- |
| `index.html` | Home page, including the project cards |
| `experience.html` | Experience page |
| `projects/` | One HTML file per project |
| `projects/_template.html` | Starting point for a new project |
| `css/style.css` | The one stylesheet used by every page |
| `images/` | All images |
| `files/` | Your CV. To update it, replace `charlotte-bevan-cv.pdf` with a new file of the same name |

## Edit text

1. Open the page on GitHub and choose the pencil icon.
2. Change the words between the tags, e.g. `<p>Your text here</p>`. Leave the tags in place.
3. Choose **Commit changes**. The live site updates a minute or two later.

The header and footer are repeated in every page, so change them in each file, including the template.

## Add a project

1. Copy `projects/_template.html` to a new file such as `projects/my-project.html`. Use lowercase letters and hyphens, and don't start the name with an underscore.
2. Replace everything in `[SQUARE BRACKETS]` and delete the sections you don't need.
3. Put the images in `images/`.
4. In `index.html`, copy an existing `<li class="project-card">…</li>` block and change its link, image and title.

## Images

- The existing images are WebP files; JPG and PNG work too.
- Resize large photos to about 1600 pixels wide before uploading.
- `width` and `height` on an `<img>` are the file's pixel size. If you replace an image, update them or delete them.
- File names are case-sensitive: `Photo.JPG` and `photo.jpg` are different files.
- Describe what each image shows in its `alt` text. Use `alt=""` only for pure decoration.

## Colours and fonts

Change the values under `:root` at the top of `css/style.css`; every page picks them up. Keep strong contrast between text and background: at least 4.5:1 ([contrast checker](https://webaim.org/resources/contrastchecker/)).

## Keep it accessible

- One `<h1>` per page, then `<h2>`, then `<h3>`, without skipping levels.
- Write links that make sense alone ("View the poster project", not "Click here").
- Keep the skip link and `lang="en-GB"` in every page.

## Preview on your computer

Download the repository and open `index.html` in a browser.

## Publish with GitHub Pages

In the repository, go to **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/ (root)` and save. The address will be <https://charlbev92.github.io/my-portfolio/>.

Don't add a `.nojekyll` file: without it, GitHub Pages leaves `_template.html` out of the live site.
