# GitHub Release Index

Browse the [public release index](https://marcuspat.github.io/releases/) for published software across Marcus Patman and the Adventure Wave Labs and Creando Tu Matrix organizations.

Each indexed release has a dedicated page with release notes and available downloads. Use the linked GitHub release for the canonical version and assets.

## Repository layout

- `index.html` lists the indexed releases.
- [`releases/`](releases/) contains the generated release pages.
- [`assets/`](assets/) contains shared styles and graphics.

The `gh-pages` branch publishes these files through GitHub Pages. To check a proposed refresh, serve the checkout from its root with `python3 -m http.server 8000`, then open <http://localhost:8000/> and follow a release link. The index reflects the last generation run. Browse GitHub directly for a newer release.

## Source organizations

- [Marcus Patman repositories](https://github.com/marcuspat?tab=repositories)
- [Adventure Wave Labs repositories](https://github.com/orgs/adventurewave-labs/repositories)
- [Creando Tu Matrix Labs repositories](https://github.com/orgs/creandotumatrix-labs/repositories)

See the [license](LICENSE) for this repository.
