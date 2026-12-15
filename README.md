# Evgeny Shcherbin — Design Portfolio 2025–2026

**Live site: https://evgencgartist.github.io/design-portfolio/**

Brand activation, event zones and 3D stands, key visuals, packaging, print and POSM for beverage, dairy and consumer brands.

Projects for Lactalis (Lactel, Santal, Président, Loko Moko), Pepsi, 7UP, Rockstar, Lipton, UzCarlsberg (Tuborg, Zatecky Gus, Sarbast, Carlsberg), Burger King, Salam Kola, Sakura and others.

## About the site

A single static page with no build step or dependencies. Open `index.html` in a browser, or visit the live site above.

- Works are grouped by client, then by project. Each project card shows the cover (the final file); clicking it opens the project viewer with all images of that project.
- Viewer: ← → images, ↑ ↓ previous/next project, scroll or double-click to zoom, drag to pan, click a thumbnail to jump, Esc to close. A project has its own link: `#p=<project-id>`.
- Data lives in the `PROJECTS` array in `index.html` between the `/*PROJECTS-START*/` and `/*PROJECTS-END*/` markers.
- Images: `img/full/<project-id>/NN.jpg` (up to 1600 px) and `img/thumb/<project-id>/NN.jpg` (up to 640 px). `01.jpg` is the cover.

## Adding or changing a project

The `PROJECTS` block and the image folders are generated from the monthly work-report folders by a build script kept outside this repository (`Portfolio Design/Claude/_scripts/build_portfolio.py`). Edit the project definitions there and re-run the script; do not edit the generated block by hand.

To add a project by hand instead: put the images in `img/full/<id>/` and `img/thumb/<id>/`, numbered `01.jpg`, `02.jpg`, …, and add an object to `PROJECTS` with `id`, `title`, `group`, `brand`, `kinds`, `date` and `images` (`f`, `t`, `w`, `h`, `fin`). New client groups go into `GROUPS`.

Client names and marks belong to their owners.
