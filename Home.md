Welcome to the rainbow-d9 wiki!

# Documentation

- [d9](https://github.com/InsureMO/rainbow-d9)
- [d9-n1](https://github.com/InsureMO/rainbow-d9/blob/main/d9-n1/README.md): the underlying module,
- [d9-n2](https://github.com/InsureMO/rainbow-d9/blob/main/d9-n2/README.md): the widget library,
- [d9-n3](https://github.com/InsureMO/rainbow-d9/blob/main/d9-n3/README.md): the Markdown parsing library.


# Actions Flow

## Build

[node-build.yml](https://github.com/InsureMO/rainbow-d9/blob/main/.github/workflows/node-build.yml)

## Release

[release.yml](https://github.com/InsureMO/rainbow-d9/blob/main/.github/workflows/release.yml)

Supported tag pattern:
- r-[0-9]+.[0-9]+.[0-9]+-alpha
- r-[0-9]+.[0-9]+.[0-9]+-alpha.[0-9]+
- r-[0-9]+.[0-9]+.[0-9]+-beta
- r-[0-9]+.[0-9]+.[0-9]+-beta.[0-9]+
- r-[0-9]+.[0-9]+.[0-9]+-canary
- r-[0-9]+.[0-9]+.[0-9]+-canary.[0-9]+
- r-[0-9]+.[0-9]+.[0-9]+-nightly
- r-[0-9]+.[0-9]+.[0-9]+-nightly.[0-9]+
- r-[0-9]+.[0-9]+.[0-9]

Will release the corresponding version to npm tag, or to latest if there no tag aligned.

```mermaid
flowchart TB
    crv([Compute Release Version]) --> cprbn([Compute Pre-release Branch Name, with Major/Minor version])
    cprbn --> crbn([Compute Release Branch Name, with Major/Minor version])
    crbn --> amv1([Align Module Version for d9-n1])
    crbn --> amv2([Align Module Version for d9-n2])
    crbn --> amv3([Align Module Version for d9-n3])
    amv1 --> cbwpt([Create/Push to Pre-release Branch with Pre-release Version Tag])
    amv2 --> cbwpt
    amv3 --> cbwpt
    cbwpt --> np1([Publish d9-n1 to NPM])
    cbwpt --> np2([Publish d9-n2 to NPM])
    cbwpt --> np3([Publish d9-n3 to NPM])
    cbwpt --> dtt([Drop Trigger Tag])
    np1 --> cbwt([Create/Push to Release Branch with Release Version Tag])
    np2 --> cbwt([Create/Push to Release Branch with Release Version Tag])
    np3 --> cbwt([Create/Push to Release Branch with Release Version Tag])
    cbwt --> dpb([Drop Pre-release Branch and Pre-release Version Tag])
    cbwt --> crwt([Create Github Release Package with Release Version Tag])

    style crv fill: #DAE8FC, stroke: #666, stroke-width: 1px
    style cprbn fill: #DAE8FC, stroke: #666, stroke-width: 1px
    style crbn fill: #DAE8FC, stroke: #666, stroke-width: 1px
    style amv1 fill: #FBE6CF, stroke: #666, stroke-width: 1px
    style amv2 fill: #FBE6CF, stroke: #666, stroke-width: 1px
    style amv3 fill: #FBE6CF, stroke: #666, stroke-width: 1px
    style cbwpt fill: #FBE6CF, stroke: #666, stroke-width: 1px
    style np1 fill: #D5E8D4, stroke: #666, stroke-width: 1px
    style np2 fill: #D5E8D4, stroke: #666, stroke-width: 1px
    style np3 fill: #D5E8D4, stroke: #666, stroke-width: 1px
    style dtt fill: #F8CECC, stroke: #666, stroke-width: 1px
    style cbwt fill: #FBE6CF, stroke: #666, stroke-width: 1px
    style dpb fill: #F8CECC, stroke: #666, stroke-width: 1px
    style crwt fill: #D5E8D4, stroke: #666, stroke-width: 1px
```

