---
hide:
  - toc
---

# Digital Brain Project - Standard Operating Procedures { #home }

These are the shared Standard Operating Procedures (SOPs) of the Digital Brain Project:
how to recruit participants, run scanning sessions, and handle the data.

**Note:** These are general procedures. Each site must also consider its own site-specific
requirements (its rooms, equipment, and local safety and ethics rules) when collecting data.

## How to contribute { #how-to-contribute }

- **To discuss or correct a specific piece of information,** visit the
  [issue tracker](https://github.com/digital-brain-project/dbp.sops/issues).
- **To edit the pages,** submit your edits as pull requests to the
  [repository](https://github.com/digital-brain-project/dbp.sops).
    - Each page is a Markdown file in the `docs/` folder, and the sidebar is defined in the
      `nav:` section of `mkdocs.yml`. To add a page, create a new `.md` file in `docs/` and
      add it under `nav:`.
    - Images, PDFs and other files go in `docs/assets/`, and are linked from a page with a
      relative path, e.g. `[sequence](assets/pdfs/file.pdf)`.
    - To preview your changes, install the required packages once, then start the preview
      server from the repository root and open <http://127.0.0.1:8000>:

        ```bash
        pip install -r requirements.txt
        mkdocs serve
        ```
