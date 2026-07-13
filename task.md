# Homepage multi-photo + section colors task

## Schema/backend — DONE
- homeConfig: heroImages (JSON array), heroBackgroundColor, galleryEnabled/gallerySectionTitle/galleryImages/galleryBackgroundColor,
  reviewsBackgroundColor. Pushed to DB. home-config route DEFAULTS updated (generic pass-through, no other route changes needed).
- lib/api.ts: HomeConfig interface + parseHeroImages/parseGalleryImages helpers. DONE.

## Admin Home Editor — IN PROGRESS
- [x] State/save mutation updated for all new fields
- [x] pickMultipleImages + removeFromList helpers (multi-select upload, works on any device via expo-image-picker)
- [x] ColorSwatchPicker + MultiImageManager reusable components added
- [x] Hero card rewired to multi-image carousel manager + background color picker
- [ ] New "Photo Gallery" card: enabled toggle, section title, MultiImageManager, ColorSwatchPicker
- [ ] Reviews card: add ColorSwatchPicker for reviewsBackgroundColor
- [ ] Add imageGrid/imageGridItem/imageGridPhoto/removeImageBtnSmall/addPhotosBtn styles

## Home screen (customer-facing) — NOT STARTED
- [ ] Hero: render swipeable/auto-rotating carousel from heroImages when present; else solid/gradient
      background using heroBackgroundColor (reuse BANNER_THEME-style mapping)
- [ ] New Gallery section: renders only if galleryEnabled && galleryImages.length>0, horizontal
      scroll images inside a colored wrapper (galleryBackgroundColor), with gallerySectionTitle
- [ ] Reviews section wrapper: apply reviewsBackgroundColor theme (bg + text contrast)

## Verification
- [ ] Typecheck mobile + backend
- [ ] Restart both servers
- [ ] Live API test: PUT home-config with heroImages/galleryImages arrays + colors, GET back, confirm shapes
- [ ] Confirm Home screen renders new sections without runtime errors
