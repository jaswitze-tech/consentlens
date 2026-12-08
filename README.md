# ConsentLens

**Photo privacy engineering and experimental AI-editing resistance.**

An independent learning project by Jasmine Switzer, Computing Science student at the University of Alberta, developed with AI assistance. Motivated by the misuse of photographs without consent, especially risks faced by vulnerable people.

## Current status

This repository currently contains a public project summary. The working prototype and tests have been prepared separately; source publication is pending confirmation. No personal photographs, assignment instructions or coursework solutions are included.

## First milestone: local metadata privacy

The Python prototype includes a desktop interface and command-line tool to inspect metadata presence and create a new sharing copy without inherited EXIF/GPS, XMP, comments or colour profiles. It applies orientation before removing metadata, refuses to overwrite existing files, and imposes file-size and pixel-count limits.

**Validation:** 14 automated tests passed locally on December 8, 2026, using synthetic images. Tests cover GPS/EXIF removal, PNG text and XMP, original preservation, orientation, transparency, overwrite prevention, invalid files, animation and input limits. Desktop dialogs and layout still need manual testing on the user's computer. CI has not run in this summary-only repository.

## What it does not do

Metadata removal does not hide faces, text or landmarks and does not prevent AI editing. This is not an anonymization tool or a guarantee that a photograph is safe to publish.

## Planned daily milestones

1. Run and review the desktop workflow locally.
2. Add a local preview without saving thumbnails automatically.
3. Cross-check metadata with an independent reader and expand malformed-input tests.
4. Review prior research, licensing, available hardware and model access.
5. Reproduce one credited image-protection method against one named editor.
6. Compare clean/protected images under matched settings and test compression, resizing and cropping.
7. Publish a reproducible evaluation, including failures and limitations.

Each session should produce a useful change, test or explanation, with honest commits rather than artificial activity.

## Prior work

- [PhotoGuard](https://github.com/MadryLab/photoguard): research on protections against selected diffusion editing workflows.
- [JPEG Compressed Images Can Bypass Protections Against AI Editing](https://arxiv.org/abs/2304.02234): important evidence that these methods have robustness limitations.

No AI-editing protection is implemented or claimed at this stage.
