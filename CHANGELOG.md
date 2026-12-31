# Changelog

The version scheme follows the other IFDD templates: `YY.MM.XY`, X is the
variant (0 development/demo, 1 first production variant, …), Y the attempt;
releases before 26.11.11 followed `YY.MM.N`.

## [26.12.14] - 2026-12-31

- Version aligned across all ifdd-de repositories (26.12.14).
- CI: apt no longer reads the Microsoft packages of the runner image, which
  sometimes answer 403; downloads are tried again.

## [26.12.13] - 2026-12-31

- Version aligned across all ifdd-de repositories (26.12.13).
- Examples: `origin` and the `c_*` terms are in the group "Origin and history"
  (`sh:group`, `sh:PropertyGroup`), as written by `ifdd-de/model`; the UI shows
  them in a section of their own. `climate.ops.example.ifdd.de` has no such
  terms and is unchanged. An instance updated from an older release keeps its
  examples (skip list).

## [26.12.12] - 2026-12-13

- Version aligned across all ifdd-de repositories (26.12.12).
- Examples: `product` with `model_name`; descriptions of `product` and
  `function` (rated and required values, `consumer`, `usedBy`);
  `location` with `inZone` and `zoneHas`. As written by `ifdd-de/model`.
- Version scheme in the texts: `YY.MM.XY` (before `YY.MM.N`).
- Example `climate.ops.example.ifdd.de`: the bounds name their unit
  (`qudt:hasUnit`, term `boundsUnit`), as written by `ifdd-de/model`.

## [26.12.11] - 2026-12-11

- Version aligned across all ifdd-de repositories (26.12.11).
- nginx `nginx/nginx-unprivileged:1.30.9-alpine-slim` (before 1.30.8).

## [26.11.11] - 2026-11-24

- Version aligned across all ifdd-de repositories (26.11.11).
- `ifdd_nginx_image` `nginx/nginx-unprivileged:1.30.8-alpine-slim` (was
  `nginxinc/nginx-unprivileged:1.30.6-alpine-slim`, stable branch). The image
  moved to the Docker Hub namespace `nginx`; `nginxinc` gets no newer releases
  (README of nginx/docker-nginx-unprivileged).
- CI: GitHub Actions pinned to commit SHAs (version as comment),
  `persist-credentials: false` on every checkout; the same in the workflows of
  the instance.

## [26.11.1] - 2026-11-14

- Documentation: the architecture diagram in `docs/en` and `docs/de` is
  PlantUML instead of Mermaid, so it also renders in PDF builds. The Sphinx
  project of the full documentation needs `sphinxcontrib-plantuml`, Java and
  Graphviz instead of `sphinxcontrib-mermaid`. `tests/docs/get_plantuml.sh`
  downloads the pinned PlantUML jar (1.2026.10) for `tests/check_docs.py`; the
  template CI installs Java and Graphviz.
- READMEs: a section on the use of large language models; the READMEs no
  longer carry test reports.

## [26.10.3] - 2026-10-30

- nginx image `nginxinc/nginx-unprivileged:1.30.6-alpine-slim` (`ifdd_nginx_image`,
  was 1.30.5).
- Documentation check: Sphinx 9.2.0 (`tests/docs/requirements.txt`).

- New example namespace `climate.ops.example.ifdd.de` for time series:
  `temperature` (unit `DEG_C`, bounds -50 to 100) and `relativeHumidity`
  (unit `PERCENT_RH`, bounds 0 to 100), with `qudt:hasQuantityKind`,
  `qudt:applicableUnit` and the bounds as `sh:minInclusive`/`sh:maxInclusive`.
  ts-api checks samples against it. The units are new examples of the unit
  template. `examples` is on the skip list: existing instances and the
  content repository take the new namespace by hand.

## [26.10.2] - 2026-10-14

- Documentation of the instance in `docs/en` and `docs/de` (Sphinx sources,
  MyST Markdown): index, setup, build and release, operations, security,
  troubleshooting, reference. The instance README is now an entry point with
  a quick start, the links and the license; its former
  sections moved into the documentation.
- `docs/_build/` in `.gitignore` of the instance.
- Template CI: `tests/check_docs.py` checks that both languages match and
  build without warnings (`tests/docs/conf.py`, `tests/docs/requirements.txt`).

- Vocabularies: one document per namespace, `<namespace>/index.jsonld`;
  nginx answers the namespace IRI and every IRI below it with that document
  (`map` + `try_files`), `index index.jsonld`, relative redirects
  (`absolute_redirect off`). Examples: the five generic namespaces and the two example domains of ifdd-de/schema, replacing the
  plain-text example `base/name`.
- New shared variables `ifdd_type_url`, `ifdd_unit_url` (the examples render their IRIs from them),
  checked by the pre-hook.
- `examples` is on the skip list: existing instances and the content
  repository take the new examples by hand.
- Labels of the two example domains shortened to plain names, as ifdd-ui
  shows them as tab titles: "Circuit breaker"/"Leistungsschalter" and
  "Maintenance"/"Wartung" (namespace and class); that they are examples
  stays in `rdfs:comment`. A test keeps namespace labels free of notes.

## [26.10.1]

First release as `ifdd-de/type`, successor of `dd4-type`.

- Variables renamed from `dd4_type_*` to `ifdd_type_*`, environment
  variables from `DD4_TYPE_*` to `IFDD_TYPE_*`.
- No image of its own any more: runs the upstream unprivileged nginx image
  (`ifdd_nginx_image`), configuration and content mounted read-only.
  `Dockerfile.nginx`, the image tag and `dd4_registry_url` are gone.
- Content from a separate clone (`IFDD_TYPE_CONTENT_DIR`, required in
  production); the template ships examples in `examples/json-ld` only.
- No router `tls`/`certresolver`/`entrypoints` labels, and therefore no
  `..._enable_tls`/`..._enable_letsencrypt` variables: the proxy sets TLS on
  its entry point. Router and service are named after the slug.
- Proxy network from `ifdd_proxy_network`, with `traefik.docker.network`.
- nginx: CORS on every response (`always`), preflight 204, hidden files never
  served, `server_tokens off`, gzip for JSON-LD, `Cache-Control` from
  `ifdd_type_cache_max_age`, directory listing from `ifdd_type_autoindex`,
  `/healthz`, port 8080, IPv4 only.
- Container: read-only root file system, `cap_drop: ALL`,
  `no-new-privileges`, health check, memory limit; no `env_file`.
- Development compose file with a port on 127.0.0.1.
- Hooks: validation of all values; the post hook only creates `.env` (the
  unused password generator of the old hook is gone).
- Static checks and a Docker smoke test in every instance; template render,
  check and smoke test over two fixtures; cruft update test.
