# Typed Commands and Value Objects in Spring Boot

Quarto Reveal.js presentation for the Engineering Standards Initiative learning series.

## Preview locally

```bash
quarto preview presentation.qmd
```

## Render for GitHub Pages

```bash
quarto render presentation.qmd
```

The project is configured to write rendered output to `docs/`, which can be used with GitHub Pages.

## Structure notes

- `title-slide: false` avoids Quarto's generated title slide.
- `slide-level: 2` makes each `##` heading a Reveal.js slide.
- The first slide is authored explicitly so the custom dark styling matches the first presentation.
