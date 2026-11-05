# Publishing

1. Review source and documentation changes. Keep real exports, credentials, caches and temporary preview HTML out of Git.
2. Run `python tools/project.py build` and `python tools/project.py test`. Check documentation links and screenshot provenance.
3. For an intentional release update, run `python tools/project.py freeze`, then `python tools/project.py verify`.
4. Commit and push with Git. Check Windows and Ubuntu CI.
5. Edit the separate Wiki Git repository directly. Clone `https://github.com/chchaoo/gpt-notebook.wiki.git`, edit the Markdown pages and sidebar, then review, commit and push with Git. The Wiki is the only manual; it is not generated from a second copy in the software repository.
6. Upload only the blank `gpt-notebook.html` to the release. Use GitHub’s automatic Source code (zip) or Source code (tar.gz) for source downloads; do not upload a duplicate archive.

Release notes are separated by language: [English](https://github.com/chchaoo/gpt-notebook/wiki/Release-Notes), [Chinese](https://github.com/chchaoo/gpt-notebook/wiki/发布说明). Verify the actual public downloads before marking a release complete.
