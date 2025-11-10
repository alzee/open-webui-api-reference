## Open WebUI API Reference

This repository provides a concise, user-friendly reference for the Open WebUI server API. The official `open-webui` documentation did not include a complete server-side API reference for end users; this project collects, clarifies, and documents the available endpoints, parameters, and usage examples to make it easier to integrate with Open WebUI.

This README explains what is included here, how to preview the docs locally, and how to contribute improvements.

Credits
-------
The source material for this API reference is largely based on the work of [@techelpr](https://github.com/techelpr). Many thanks for the original reference and for making it available.
- Complete API Reference (discussion): https://github.com/open-webui/open-webui/discussions/16402
- OpenWebUI API - Complete Reference Documentation (source): https://github.com/techelpr/docs/blob/main/docs/getting-started/api-reference.md
- Added Complete API Reference (PR): https://github.com/open-webui/docs/pull/648

What you'll find in this repository
-----------------------------------

- A generated HTML book under the `book/` directory (pre-built site). Open `book/index.html` to browse the documentation locally.
- Source Markdown files in the `src/` directory. The main API reference source is `src/api-reference.md` (with a Chinese translation in `src/api-reference-zh.md`).
- Styling and JS used for the static site are included under `book/`, `css/`, and `js/`.

Previewing locally
-------------------

If you want to preview the documentation locally, you have two main options:

1. Use the pre-built static site in `book/` (fast):

    ```
    python -m http.server --directory book 8000
    ```
    Then open http://127.0.0.1:8000 in your browser.

2. Rebuild from source with [mdBook](https://rust-lang.github.io/mdBook/) (recommended if you plan to edit the docs):

    - Install mdBook (requires Rust/Cargo):
        ```
        cargo install mdbook
        ```

    - Build the book:
        ```
        mdbook build
        ```

    - Or serve with live-reload while editing:
        ```
        mdbook serve
        ```

   Then open the address printed by mdBook (usually http://localhost:3000).

Where to edit
-------------

- Edit English source: `src/api-reference.md` and other files in `src/`.
- Edit Chinese translation: `src/api-reference-zh.md`.
- Update the table of contents in `src/SUMMARY.md` when adding new pages.

When you are ready, build the book (`mdbook build`) and open `book/index.html` or serve locally with `mdbook serve`.

Contributing
------------

We welcome improvements. To contribute:

1. Fork this repository.
2. Edit the Markdown files under `src/` with your changes.
3. Run `mdbook build` locally to verify formatting and links.
4. Open a pull request with a clear description of your changes.

If you're not familiar with mdBook, you can also open a small change directly to the pre-built HTML (`book/`), but editing `src/` is preferred so changes are reproducible.

Notes and assumptions
---------------------

- This repository provides documentation only; it does not run or host the Open WebUI server.
- Where API examples are provided, they are illustrative. Always test against the Open WebUI instance you intend to use.

Contact
-------

For questions, open an issue or discussion in the upstream `open-webui` or this repository.

Acknowledgements
----------------

Thanks again to all contributors, especially [@techelpr](https://github.com/techelpr) for the foundational API reference.
