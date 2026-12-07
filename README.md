# SparrowSQL

## Learn SQL by writing it, running it, and understanding the result

SparrowSQL is an interactive SQL learning project built around a digital lesson book and a live practice lab. Learners can work through exercises, inspect tables and results, and get contextual feedback from a sparrow companion.

[Source code](https://github.com/theponytailguy/sparrowSQL)

## Learning experience

- **Interactive lesson book:** explanations, runnable examples, quizzes, and practice blocks.
- **Live SQL lab:** guided exercises and an open playground.
- **Database exploration:** inspect available tables, columns, and query results.
- **Sparrow guidance:** feedback, progressive hints, and SQL keyword explanations.
- **Learning progress:** progress and achievement components in the application source.
- **Interactive visuals:** book interactions and Three.js scene components.

The checked-in site describes its query engine as SQLite compiled to WebAssembly through sql.js. The project uses React and TypeScript, with Motion and React Three Fiber imports in the source.

## Current repository status

This repository contains application source, assets, test files, and a previously built static site in `docs/`.

The source checkout is currently incomplete: the root `package.json`, dependency lockfile, development configuration, and some imported modules are missing. For example, the lab imports `src/lib/sqlEngine`, which is not included in the current tree. A fresh source build therefore needs those files restored first.

## Preview the checked-in site

To inspect the existing static output locally, clone the repository and serve the `docs/` directory over HTTP:

```bash
git clone https://github.com/theponytailguy/sparrowSQL.git
cd sparrowSQL
python3 -m http.server 8000 --directory docs
```

Open [localhost:8000](http://localhost:8000). This serves the committed build; changes to `src/` will not appear until the source build setup is restored and a new build is generated.

## Project map

| Location | Purpose |
| --- | --- |
| `src/App.tsx` | Main lesson book and live lab layout |
| `src/components/book/` | Interactive lessons, examples, quizzes, and exercises |
| `src/components/lab/` | SQL editor, schema explorer, results, and tutor panels |
| `src/components/three/` | Interactive 3D scene components |
| `src/lib/curriculum/` | Published curriculum files and datasets |
| `src/hooks/` | Progress, theme, viewport, and device helpers |
| `public/` | Source assets and static resources |
| `docs/` | Previously built static website and bundled assets |
| `e2e/` | End-to-end test source |
| `scripts/` | Asset-generation utilities |

## Development priorities

1. Restore the full source tree, dependency manifest, lockfile, and build configuration.
2. Confirm a clean installation and production build.
3. Reconnect and run the existing unit and end-to-end tests.
4. Check lesson navigation, query execution, schema exploration, hints, and mobile behaviour.
5. Confirm the intended public URL and align the site's canonical metadata before publishing a fresh build.

Test files are included, but a runnable test setup is not currently present in this checkout.

## Contributing

Contributions can improve SQL explanations, exercises, hints, accessibility, and the learning interface. Restore the build setup before submitting changes that depend on compiling the application, and include focused verification for the behaviour being changed.

## License

No repository-wide license has been specified. Existing third-party and per-file notices should be preserved.

---

Made for curious learners, one query at a time.

