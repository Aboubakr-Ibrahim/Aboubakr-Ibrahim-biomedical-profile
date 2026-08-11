# Publishing checklist

1. Confirm the final production domain in the canonical, Open Graph and JSON-LD URLs in `index.html`.
2. Confirm the public email, LinkedIn and GitHub links.
3. Open every CV PDF and verify that download links use the intended filename.
4. Deploy the entire folder so all `assets/` paths remain unchanged.
5. Test the live HTTPS deployment at 1440 px, 768 px, 390 px and 320 px widths.
6. Run one hosted Lighthouse test after deployment; local-file and local-server results are not equivalent to the CDN result.
7. Re-test email, LinkedIn, GitHub and CV actions on the live domain.
8. Submit `sitemap.xml` after the final domain is confirmed.

Do not remove the accessibility labels, modal descriptions or `publish.css` link during future edits.
