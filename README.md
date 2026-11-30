# montlakemovement.github.io

The website for Montlake Movement: the home page, privacy policy and support page used by the App Store
listing. Plain static HTML served by GitHub Pages at https://montlakemovement.github.io/; no build step.

- `index.html`: marketing page
- `privacy.html`: privacy policy (the store's "Privacy Policy URL"); it must change before the app's camera or
  data handling does (see PRIVACY.md in the app repo)
- `support.html`: support, FAQ, terms and credits (App Store "Support URL")
- `img/`: screenshots from the app repo's gallery renders (`test_gallery/out/`), the share image, and the mark
  (`img/mark.svg`, drawn by hand; also `favicon.*` and `apple-touch-icon.png`)
- `video/`: the trailer and its poster, made by `tool/make_trailer.sh` in the app repo (`store/web/video/`)
- `fonts/`: Fredoka (SIL Open Font License), self-hosted so the site loads nothing from third parties
