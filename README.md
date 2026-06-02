# Pet-Studio

This repository stores generated pet asset outputs for the Pet-Studio workflow.

The current package is `pink-chibi`, a small anime-style chibi pet with exported deliverables, QA artifacts, and request metadata.

## Included Package

### pink-chibi

- Request metadata: `pink-chibi/pet_request.json`
- Final spritesheet: `pink-chibi/final/spritesheet.webp`
- Final validation report: `pink-chibi/final/validation.json`
- QA review summary: `pink-chibi/qa/review.json`
- QA run summary: `pink-chibi/qa/run-summary.json`
- Preview animations: `pink-chibi/qa/previews/`
- Export bundle: `pink-chibi/pink-chibi-pet.zip`

## Animation States

The package includes the following states:

- idle
- running-right
- running-left
- waving
- jumping
- failed
- waiting
- running
- review

## Repository Structure

```text
pink-chibi/
  pet_request.json
  final/
    spritesheet.webp
    validation.json
  qa/
    contact-sheet.png
    review.json
    run-summary.json
    previews/
  pink-chibi-pet.zip
```

## Notes

- This repository is primarily for asset delivery and review artifacts.
- The validation report currently indicates a successful spritesheet check with no reported errors or warnings.