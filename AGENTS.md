# img - public images

Images for our roleplay projects, linked by URL from the platforms that show them. Everything in this repo is public.

## Layout

`<project>/<slug>/<id>.webp`

- `<project>`: one folder per exported project. Once a project ships, its folder is frozen so its links keep working.
- `<slug>`: a character, place or thing, in lowercase with underscores.
- `<id>`: the slot number. Each project's prompt says what the numbers mean.

URL: `https://raw.githubusercontent.com/AlbertMoropoulos/img/main/<project>/<slug>/<id>.webp`

## Rules

- Only `.webp` images, plus this file, `CLAUDE.md` and `README.md`. No text, notes, data or scripts.
- Images arrive only through a project's export from the private workspace, already sized and stripped of metadata. Never add, edit or rename an image here by hand.
- Never delete or rename a shipped project's files: live prompts point at them. Deleting wouldn't hide them anyway, because git keeps every old version public.
