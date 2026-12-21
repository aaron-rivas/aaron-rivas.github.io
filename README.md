# aaron-rivas.github.io

Personal engineering portfolio, built with Jekyll and hosted on GitHub Pages.

## Where to edit what

| To change... | Edit this file |
| --- | --- |
| Name, tagline, email, LinkedIn, resume path, headshot, site URL | `_config.yml` |
| About paragraphs | `_data/about.yml` |
| Experience list | `_data/experience.yml` |
| Skills | `_data/skills.yml` |
| Honors | `_data/honors.yml` |
| A project's text, stats, images, video | `_projects/<project>.md` |
| Colors and fonts | `assets/css/style.css` (top of the file) |

## Adding media

1. Upload images to the project's folder in `assets/img/` (JPG or PNG, under ~1 MB each).
2. Paste the path into that project's file, e.g. `hero_image: "/assets/img/robotic-hand/hero.jpg"`.
3. Videos: upload to YouTube as **Unlisted**, copy the ID from the link (`youtu.be/ID`), and paste it into `youtube_id`.

## Adding a project

Copy any file in `_projects/`, rename it (e.g. `vise-handle.md`), edit the settings at the top, and set `order` to its position on the home page.

## Hiding a project

Set `published: false` at the top of its file.

## Replacing the resume

Upload the new PDF to `assets/resume/` with the same name, `Aaron_Rivas_Resume.pdf`, and choose to replace the old file.
