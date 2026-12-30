# Source of motivation

A distraction-free page of hand-picked YouTube videos, shared by everyone who opens it.

- **Publish a video**: paste a YouTube link, name it, pick a section, press Publish. It goes into the shared list, and pages that are already open pick it up within about 15 seconds.
- **Edit list → Remove**: asks for the removal password, then removes the video for everyone. Undo is offered for a few seconds.

## Technologies

Plain HTML, CSS and JavaScript (no build step), Netlify Functions, and Netlify Database (Postgres) with Drizzle ORM.

## Removal password

Stored in the `REMOVE_PASSWORD` environment variable on the Netlify project. Until it is set, removing is switched off. After changing it, deploy again so the site picks it up.

## Run locally

```bash
npm install
netlify dev
env -u NETLIFY_DB_URL netlify db migrations apply   # in a second terminal, first run only
```

Set `REMOVE_PASSWORD` in a local `.env` file to try removing.
