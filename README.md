# EDVSTR Home

The root-domain home for EDVSTR's public projects. Pong Arcade, QuizCove, and
Free are served from their own directories on the same origin:

- `/Pong/`
- `/QuizCove/`
- `/Free/`

Each project keeps its own app and assets, with a link back to this homepage.
The GitHub Pages workflow deploys the entire repository to
`https://edvstr-new.github.io/`.

The AdSense loader is included on the homepage and project pages using the
existing publisher ID. Ads still require the site and ad settings to be active
in the AdSense account.
