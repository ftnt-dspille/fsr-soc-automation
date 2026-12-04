# soc-automation-with-fsr

Hands-on SOC automation with FortiSOAR, published at
https://ftnt-dspille.github.io/fsr-soc-automation/

Built from the same Hugo/relearn skeleton as the NOC workshop
(fsr-noc-automation): `config.toml` for the offline/internal build,
`config.github.toml` layered on top for GitHub Pages, vendored
hugo-theme-relearn under `themes/`.

## Build locally

```bash
hugo --config config.toml,config.github.toml --destination public
```
