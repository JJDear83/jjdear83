# JJ Dearborn – draft website

This is a portable Quarto website source project. It is intended for Quarto 1.8.27 (the version that worked on your Mac). No R, Python, npm or external fonts are required.

## Try it locally

1. Unzip the package in Documents. It creates a separate folder called jjdearborn-website-draft so your existing project is not overwritten.
2. Open that folder in VS Code (File > Open Folder).
3. In Terminal, run:

    cd ~/Documents/jjdearborn-website-draft
    quarto preview

If you still have an old preview process open, press Control+C in that terminal first.

## Edit it

- _quarto.yml: navigation and site configuration.
- styles.css: colors, typography and layout.
- index.qmd: homepage.
- about.qmd, research.qmd, publications.qmd, speaking.qmd, cv.qmd: content.
- images/: supplied archival images.
- colophon.qmd: design and image credits.

Save Markdown changes to update the preview. To stop the local server, use Control+C. To produce the static site without starting a server, run quarto render.

## Before launch

Confirm PhD enrollment status, current affiliations, CV publication dates and original image credits/rights. Add public contact details and social links only if desired. The small images are the supplied originals, and higher resolution copies can replace them later with the same filenames. The project is local only; it has not been published. GitHub Pages configuration is deliberately deferred until we approve the design and content.
