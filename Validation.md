# Validation

The regression suite includes 293 JavaScript tests, 12 Python tests and actual bundled-script offline startup checks. [CI](https://github.com/chchaoo/gpt-notebook/actions/workflows/ci.yml) restores locked dependencies, verifies the manifest, rebuilds the blank HTML without byte changes and runs tests on Windows and Ubuntu.

Documentation screenshots were captured from the real application with generated fictional English and Chinese archives, covering reading, the editor, read-only history details and export settings. They demonstrate those screens; they are not a claim of complete visual acceptance across all layouts or platforms.

Native file permissions, actual print/PDF output, forced exit and power-loss behavior are not covered by these screenshots. Automated disk-adapter checks do not establish cross-file crash atomicity. No zero-error claim is made.

The current release also checks folder/ZIP mode persistence, metadata cleanup and failure rollback, starred chats, incremental imports, and Obsidian links and math. Representative exported formulas were rendered in MathJax. The Obsidian desktop application was outside this test scope.
