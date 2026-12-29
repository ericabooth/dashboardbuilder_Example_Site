# dashboardbuilder example gallery

Live demo site for [`dashboardbuilder`](https://github.com/ericabooth/dashboardbuilder-stata-public),
a Stata command that builds self-contained, interactive HTML dashboards from your data.

**Live site:** https://ericabooth.github.io/dashboardbuilder_Example_Site/

Each `*.html` file here is a self-contained dashboard generated from Stata. Open a file to use the
dashboard, or view its source to see the code you would edit. `index.html` is the gallery landing page.

## Regenerate

From this folder, in Stata 16+ with `dashboardbuilder` installed:

```stata
do build_site.do
```

That rewrites `auto_quick.html`, `state_explorer.html`, `lifeexp.html`, and `auto_filter.html` from
datasets that come with Stata. `county_map_dashboard.html` and `chart_embed.html` also need
[`sparkta2`](https://github.com/ericabooth/sparkta2-stata-public), because they embed a sparkta2 map
or chart with `dashboardbuilder panel html`; `build_site.do` skips them if `sparkta2` is not installed.

## Install dashboardbuilder

```stata
ssc install dashboardbuilder
```

© 2026 Eric A. Booth. MIT license.
