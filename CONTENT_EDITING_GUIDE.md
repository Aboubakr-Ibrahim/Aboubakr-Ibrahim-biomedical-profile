# Content editing guide

The portfolio is a static website. It has no database or administration dashboard, but adding or removing evidence is straightforward when the existing card pattern is copied exactly.

## Before editing

1. Duplicate the complete folder as a backup.
2. Add new files inside the matching `assets/` folder.
3. Use lowercase filenames with hyphens and no spaces.
4. Optimize certificate and photo images for the web.

## Add an internship photograph

Open `index.html`, find the `evidence-gallery` section and duplicate one complete `.evidence-item` button. Update its `data-image`, `data-title`, `data-description`, nested image `src` and `alt`, visible label and caption. Place the image in `assets/images/experience/`.

The existing JavaScript automatically includes the new card in the viewer, counter, arrow navigation, keyboard navigation and touch swipe system.

## Remove an internship photograph

Remove one complete `.evidence-item` button from `index.html`. Do not remove only its nested image or text. The viewer count updates automatically.

## Add a certificate

Find `credentials-grid` in `index.html` and duplicate one complete `.credential-card` button. Update its `data-category`, `data-image`, `data-title`, image, label, title and description. Put the image in `assets/certificates/`.

The certificate viewer and counter update automatically. Use an existing category value so the filters continue to work.

## Remove a certificate

Remove one complete `.credential-card` button. Verify that the image is not referenced elsewhere before removing the asset file.

## Writing pattern

- Headline: lead with employer value or the problem solved.
- Description: explain evidence, method and result in two short sentences.
- Avoid unsupported claims such as “expert,” “certified” or “clinically validated.”
- Keep card titles below 55 characters where possible.
- Keep card descriptions between 18 and 40 words.

## After every edit

Test the website at 1440 px, 768 px, 390 px and 320 px. Open the edited viewer, test both arrows, press Escape and verify that the page returns to the same scroll position.
