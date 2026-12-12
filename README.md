# homeassistant



<!--TOC-->

- [Installation process](#installation-process)

<!--TOC-->

## Installation process

The installation is entirely managed by Argocd.

A `Makefile` is present here for inspection only. `make install` is intentionally blocked
(it always aborts with the ArgoCD banner); use the read-only targets:

```shell
#> make template ENV=<ENV>   # render the chart
#> make dry-run ENV=<ENV>    # helm dry-run
#> make logs                 # follow pod logs
``
