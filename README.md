# ConsentLens

**A local photo-privacy tool and a future research workbench for AI-editing resistance.**

The goal is to give people more control over what they share, motivated by the misuse of photos without consent. Version 0.1 handles embedded metadata. It **does not prevent AI editing**, recognize consent, anonymize faces or make a photo safe to publish.

## What works today

- A desktop file picker and command-line interface; images stay on your computer.
- Metadata presence checks that do not print coordinates, camera identifiers or tag values.
- EXIF-orientation correction followed by a fresh, lossless PNG built from decoded pixels.
- Removal of inherited EXIF/GPS, XMP, comments, PNG text and ICC profiles.
- Original preservation and exclusive output creation: existing files are never overwritten.
- Static JPEG, PNG and WebP input; 20 MiB compressed and 24 MP decoded limits.
- Automated tests using synthetic fixtures, with no personal photos in the repository.

There is no application telemetry, upload endpoint, AI API or image logging. Installing dependencies and GitHub CI use the network; processing does not.

## Run locally

Python 3.11+ is required. Run these commands from the repository folder:

```bash
python -m venv .venv
# macOS / Linux:
source .venv/bin/activate
# Windows PowerShell instead: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m consentlens
```

The desktop interface requires Tkinter (included in many Python installers; Linux may need its distribution's Python Tk package). Choose an image, review the presence summary, and export to a **new** PNG filename. The interface is intended for a trusted local machine, not a remotely hosted service.

Prefer a terminal?

```bash
python -m consentlens inspect /path/to/input.jpg
python -m consentlens clean /path/to/input.jpg /path/to/sharing-copy.png
python -m unittest discover -s tests -v
```

Output filenames are selected by the user; choose a neutral name before sharing. Personal inputs and outputs should stay outside the repository. The ignored `inputs/`, `outputs/` and `private/` folders are additional safeguards, not an access-control boundary.

## Important limits

- Faces, text, reflections, landmarks and other identifying **pixels remain visible**. Pixel-embedded watermarks and steganography are not removed.
- No AI protection is implemented. Metadata removal and an opt-out notice cannot compel an editor or website to respect consent.
- No identity verification, abuse detection, malware sandbox or forensic sanitization guarantee is provided.
- PNG export can be larger than the input. Removing ICC colour profiles and converting CMYK may change colour appearance. HDR/high-bit-depth modes and animated images are rejected.
- Input files remain where they were; backups, cloud-sync folders and OS file-picker history are outside the app's control.
- Inspection lists common metadata categories, not every possible container field. Export uses a fresh pixel buffer rather than relying on that list to strip metadata.

## Research direction

The next phases will evaluate whether a research-based perturbation can reduce editing success against **one named model and configuration**, and how compression, resizing and cropping affect it. Model access, hardware cost, licensing and ethical test data must be checked before that phase. There are no model-protection results yet.

PhotoGuard is prior work, not our invention. It demonstrates adversarial protection against selected diffusion editing workflows; subsequent research shows important compression weaknesses. We will credit any adapted code and preserve its licence.

- [PhotoGuard repository](https://github.com/MadryLab/photoguard)
- [JPEG Compressed Images Can Bypass Protections Against AI Editing](https://arxiv.org/abs/2304.02234)
- [Pillow image API](https://pillow.readthedocs.io/en/stable/reference/Image.html)

See [the threat model](docs/THREAT_MODEL.md), [daily roadmap](docs/ROADMAP.md), and [development log](docs/DEVLOG.md).

## Authorship

Jasmine Switzer, Computing Science student at the University of Alberta. Developed with AI assistance as an independent learning project. Work is documented so implementation choices, tests and limitations can be explained and reviewed. No coursework solutions or assignment instructions are included.
