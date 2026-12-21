# Tiffany Zhang — portfolio website

Static, responsive HTML/CSS portfolio. No build, package manager, or dependencies required.

## Update your existing GitHub Pages site

1. Back up your existing `tiffanyzhangg.github.io` repository or make a new branch.
2. Extract the ZIP. Copy the contents of the extracted portfolio directory (including `assets/`, CSS, HTML, and `.nojekyll`) to the root of your existing repository. Preserve unrelated files; replace the old `index.html` only after reviewing the new design.
3. Commit and push to the branch currently configured in Settings → Pages. If Pages is already serving the root of your main branch, leave the settings as they are.
4. Visit https://tiffanyzhangg.github.io/ after GitHub completes deployment. If needed, check Actions for build status.

Local preview: open index.html, or run `python3 -m http.server 8000` in the portfolio directory and visit http://localhost:8000.

## Update content

- index.html: introduction, project cards, research experience, technical skills, contact.
- giraf.html / pupper.html / rem.html: case study pages.
- style.css: visual design and responsive layout.
- assets/: actual photo, resume, research poster, and compressed BDML videos. Demo video audio was removed during compression. The Pupper video is linked through a clickable YouTube thumbnail, avoiding blocked embedded playback.
- Before making the site public, confirm permission for research media and verify all personal/project details, particularly the individual contributions to rem and the reported accuracy of Pupper. The GIRAF results report average pickup rate, not a formal test of bimanual performance.

All internal project and asset links are relative to the repository root.
