> Ticket: oc:9094
> Stato: approvata il 2026-12-02

# Link «Apri PDF» della traccia: API dello shard e colore primary

L'overview completa sta in wm-webapp:
`docs/features/9094-link-apri-pdf-della-traccia-api-dello-shard-e-colore-primary/overview.md`.

## Requisiti

- <a id="r3"></a>**R3** — `OPTIONS` dichiara `ec_pdf_enabled`, il flag della stampa PDF emesso da
  wm-package (oc:8982), con il nome in snake_case che il backend usa; `print_track_enable` resta,
  deprecato.

## Moduli toccati

- `src/config.ts`.
