
# EASI notes for TerriaMap fork

EASI uses a customised fork of TerriaMap.
We build a customised TerriaMap image, store it in ECR and refer to it from flux for each deployment.

This doc describes creating and vulnerability testing the ***easi-terriamap*** image.


## Upstream TerriaMap

The EASI fork is currently based from [TerriaJS/TerriaMap](https://github.com/TerriaJS/TerriaMap) v0.4.8.
This is expected to be the last version available at this repository.

The TerriaJS team have now merged the development of TerriaMap to the [TerriaJS/terriajs](https://github.com/TerriaJS/terriajs) monorepo,
in the path `TerriaJS/terriajs/apps/terriamap`.

A new approach to updating from upstream will be required the next time we update *easi-terriamap*.

### Future upstream migration options

**Option: port `apps/terriamap` into the EASI fork**

- Create a separate proof-of-concept branch
- Import the active app implementation and adapt Yarn/EASI build files to the monorepo's pnpm/workspace structure
- Port the EASI customisations (trusted server, dynamic disclaimer, proxy configuration, package dependencies, Docker/ECR workflow) and CI changes
- Keep the standalone fork deployable until the proof-of-concept has passed build, runtime, and image-scan validation

**Option: maintain EASI inside a TerriaJS monorepo fork**

- Fork `TerriaJS/terriajs` or maintain an EASI workspace branch
- Add EASI overlays and deployment assets to the monorepo
- Requires ownership of monorepo pnpm, workspace catalog, Turbo, CI, Docker, and upstream synchronization processes
- Prefer this only when regular monorepo alignment is needed and the team can support the additional maintenance cost


## EASI customisations

Review and apply these when the upstream source is changed.

Keep this repo as a small overlay on upstream TerriaMap.
Everything else should stay as close to upstream as possible (or be documented here as an exception).
The key EASI-specific differences are:

| Change | File | Description |
|--|--|--|
| Add trusted server for EASI/ADIAS integration | `index.js` | `TrustedServers.add("insitu.adias.aquawatchaus.space", "443")` |
| Dynamic disclaimer support | `lib/Views/showGlobalDisclaimer.ts` | Use `globalDisclaimer.dynamic` when configured, otherwise falls back to default text |
| EASI deployment path/documentation | `README-EASI.md` | Docker/ECR workflow for *easi-terriamap* image build and publish |
| EASI runtime/dependencies | `serverconfig.json` | Simpler proxy list |
| Container and OS package refresh | `Dockerfile` | Update the Node/Debian base to resolve vulnerabilities. Refresh OS packages with `apt-get upgrade ...` |
| JavaScript dependency refresh | - `package.json`<br>- `yarn.lock` | Upgrade node/npm packages to resolve vulnerabilities - use the `resolutions` section which acts as version overrides.<br>Regenerate `yarn.lock` with `yarn install` |
| Vulnerability verification | - Run Trivy and/or Scout and review reports<br>- `README-EASI.md` | Record the Critical CVEs and actions to resolve them |


## Upstream merge recipe

### Merge from upstream

Use this pattern when syncing from TerriaJS/TerriaMap into this fork.

```bash
git clone -b easi-develop https://github.com/csiro-easi/TerriaMap.git
cd TerriaMap

git checkout -b sync-upstream-vX.Y.Z
git remote add upstream git@github.com:TerriaJS/TerriaMap.git
git fetch upstream --tags
git merge upstream/main
```

Conflict resolution:
- Prefer upstream by default
- Re-apply/retain the EASI-specific differences listed above
- For `yarn.lock`: usually take upstream lockfile as the base, then verify/update

### Build and verify node application

1. Run `yarn install` (will rebuild the lockfile if required)
   - or `yarn install --frozen-lockfile` (will reuse the lockfile)
1. Run `yarn build`
1. Run `yarn lint`, or optionally `yarn prettier-check` (for opinionated formatting)

**Optional:**

> Node audit operations just look at the node environment, whereas Trivy and Scout assess the full image (OS + node).

1. Run `yarn audit [--groups dependencies]` or `npm audit [--omit=dev]` to audit package versions in the lock files
   - The `[...]` focus on the core dependencies and ignore the "dev" dependencies

**Trouble-shooting:**

`terriajs-server`/TerriaMap dependency mismatch
   - Keep `terriajs-server` pinned to `5.0.0` in `package.json` for deterministic builds
   - The  mismatch warning is a string-compare against TerriaJS's `"*"` range and can
     appear even when Yarn resolves to `5.0.0`.

Available TerriaJS versions: https://registry.yarnpkg.com/terriajs-server/.

### Build docker image

Build a local image with `docker build --platform=linux/amd64 -t easi-terriamap .`.

It can be helpful to consider this a release candidate (for local tracking) before a final image is pushed to ECR, e.g:
- `easi-terriamap:yyyy.mm.NN-rcX` *where yyyy=year, mm=month, NN=index of releases this month, rcX=optional release candidate number X*

### Vulnerability tests

Scan the image with Trivy and/or Docker Scout

`trivy image --scanners vuln --format json --output trivy-terriamap-rcX.json easi-terriamap:latest`

Review each **Critical** issue and address them (e.g., search for `"Severity": "CRITICAL"`)
- Try updating the base image, OS installs or node packages as required
- Repeat the **Build and verify** steps until no Critial issues remain

It can be helpful to record the state of the Critical issues for each "RC" in a section below.
This helps keep a record of relevant changes and customisations.

- We find the Trivy json output to be easier to review the offending and fixed versions of each package.
- We find some differences in the set of Critical issues identified by Trivy and Scout so its worth reviewing both.
- Group CVEs by their affected packages (multiple CVEs may refer to the same package versions).

> Ensure there are no Critical issues at the time the image is pushed to ECR


### Test terriamap locally

Optional. To run the app in a local container follow this pattern

```bash
localhost$ docker run -it --platform=linux/amd64 --publish 3001:3001 --name terria easi-terriamap:latest /bin/bash

# optionally copy in test config files
# docker cp ./prod-files/serverconfig.json terria:/app/
# docker cp ./prod-files/wwwroot/config.json terria:/app/wwwroot/
# docker cp ./prod-files/wwwroot/init/*.json terria:/app/wwwroot/init/

node@-----:/app$ node ./node_modules/terriajs-server/lib/app.js --config-file serverconfig.json

# In a browser: localhost:3001
```

> The config and init JSON files in this repo are simplified versions of what is deployed. Replace these for local testing if required.
Each deployed instance can provide its own config and init JSON files, which are written to the container by flux/helm and called in the deployed container accordingly.


### Push image to ECR Global (EASI-CSIRO)

ECR repository must exist before push.

```bash
export AWS_ACCESS_KEY_ID=$(AwsAccessKeyID)
export AWS_SECRET_ACCESS_KEY=$(AWSSecretAccessKey)
export AWS_SESSION_TOKEN=$(AWSSessionToken)

# Where yyyy=year, mm=month, NN=index of releases this month, rcX=optional release candidate number X
# Only need to push a release candidate if its needed for live testing, else local testing should be sufficient
# Increment the release index if further updates are required
export TAG=yyyy.mm.NN[-rcX]

aws ecr get-login-password --region=ap-southeast-2 | docker login --username AWS --password-stdin 444488357543.dkr.ecr.ap-southeast-2.amazonaws.com
docker tag easi-terriamap:latest 444488357543.dkr.ecr.ap-southeast-2.amazonaws.com/easi-terriamap:$(TAG)
docker push 444488357543.dkr.ecr.ap-southeast-2.amazonaws.com/easi-terriamap:$(TAG)
```

### Update tag in Flux

| Image tag defined in... | Used by |
|--|--|
| `csa-easi-flux-platform-admin/easi/base/terriamap/map_portal.yaml` | csiro, asia, sub-apse2 |
| `csa-easi-flux-platform-admin/tenants/easi-csiro/cenv-tern-team/georapp.yaml` | geo-rapp |


## Recent Trivy/Scout results

### easi-terriamap:2026.12.2

Upgrade base to `trixie` and add some npm constraints.

Scout summary:
- Base image `node:24-trixie-slim` reports 23 x High, 7 x Medium, 19 x Low. 10 Dec 2026. Vulnerability spread consistent with other slim variants
- easi-terriamap reports 64 x High, 54 x Medium, 28 x Low.
- Constrained npm versions in `package.json`
   - "cross-spawn": "^7.1.0",
   - "fast-xml-parser": "^4.5.4",
   - "proxy-addr": "^2.0.8"

| Severity | Scout/<br>Trivy/<br>x=both | Base/<br>Node/<br>x=both |CVE | Summary | Action |
|--|--|--|--|--|--|

### easi-terriamap:2026.12.0-rc1

Build from upstream code `terriamap:0.4.8`.

Scout summary:
- Base image `node:24-slim` reports 23 x High, 7 x Medium, 27 x Low. Last updated 10 Dec 2026. Vulnerability spread consistent with other slim variants
- easi-terriamap reports 3 x Critical, 72 x High, 59 x Medium, 35 x Low.

| Severity | Scout/<br>Trivy/<br>x=both | Base/<br>Node/<br>x=both |CVE | Summary | Action |
|--|--|--|--|--|--|
| Critical | x | b | [CVE-2023-45853](https://security-tracker.debian.org/tracker/CVE-2023-45853) | zlib1g | @1:1.2.13.dfsg-1+deb12u1<br>-> move to trixy, forky base |
| Critical | x | n | [CVE-2026-137199](https://nvd.nist.gov/vuln/detail/cve-2026-137199) | npm/cross-spawn | @7.0.3, @7.0.6<br>-> 7.1.0, 6.0.7 |
| Critical | x | n | [CVE-2026-25896](https://nvd.nist.gov/vuln/detail/cve-2026-25896) | npm/fast-xml-parser | @4.5.3<br>-> 5.3.5, 4.5.4 |
| Critical | x | n | [CVE-2026-90711](https://nvd.nist.gov/vuln/detail/cve-2026-90711) | npm/proxy-addr | @2.0.7<br>-> 2.0.8 |

### easi-terriamap:2026.05.0

444488357543.dkr.ecr.ap-southeast-2.amazonaws.com/easi-terriamap:2026.05.0

Scout summary
- Base image `node:20-bookworm-slim` reports 7 x Critical, 69 x High, 40 x Medium, 53 x Low.
- easi-terriamap reports 5 x Critical, 74 x High, 68 x Medium, 22 x Low.

| Severity | Scout/<br>Trivy/<br>x=both | Base/<br>Node/<br>x=both | CVE | Summary | Action |
|--|--|--|--|--|--|
| Critical | x | b | [CVE-2026-59873](https://nvd.nist.gov/vuln/detail/cve-2026-59873) | npm/tar | @6.2.1<br>-> 7.5.19 |
| Critical | x | x | [CVE-2026-137199](https://nvd.nist.gov/vuln/detail/cve-2026-137199) | npm/cross-spawn | @7.0.3, @7.0.6<br>-> 7.1.0, 6.0.7 |
| Critical | x | b | [CVE-2026-13221](https://nvd.nist.gov/vuln/detail/cve-2026-13221)<br>[CVE-2026-42496](https://nvd.nist.gov/vuln/detail/cve-2026-42496)<br>[CVE-2026-8376](https://nvd.nist.gov/vuln/detail/cve-2026-8376)<br>[CVE-2026-57433](https://nvd.nist.gov/vuln/detail/cve-2026-57433)<br>[CVE-2026-12087](https://nvd.nist.gov/vuln/detail/cve-2026-12087) | perl-base | @5.36.0-7+deb12u3<br>-> 5.36.0-7+deb12u4 |
| Critical | t | b | [CVE-2026-33845](https://nvd.nist.gov/vuln/detail/cve-2026-33845)<br>[CVE-2026-42010](https://nvd.nist.gov/vuln/detail/cve-2026-42010) | libgnutls30 | @3.7.9-2+deb12u6<br>-> 3.7.9-2+deb12u7 |
| Critical | t | b | [CVE-2023-45853](https://security-tracker.debian.org/tracker/CVE-2023-45853) | zlib1g | @zlib1g@1:1.2.13.dfsg-1 |
| Critical | x | n | [CVE-2026-41242](https://nvd.nist.gov/vuln/detail/cve-2026-41242) | npm/protobufjs | @8.0.0<br>-> 8.0.1, 7.5.5, 6.11.6 |
| Critical | x | n | [CVE-2025-7783](https://nvd.nist.gov/vuln/detail/cve-2025-7783) | npm/form-data | @2.3.3<br>-> 2.5.4, 3.0.4, 4.0.4 |
| Critical | x | n | [CVE-2026-25896](https://nvd.nist.gov/vuln/detail/cve-2026-25896) | npm/fast-xml-parser | @4.5.3<br>-> 5.3.5, 4.5.4 |
| Critical | x | n | [CVE-2026-90711](https://nvd.nist.gov/vuln/detail/cve-2026-90711) | npm/proxy-addr | @2.0.7<br>-> 2.0.8 |
| Critical | IMT | n | [CVE-2026-111497](https://nvd.nist.gov/vuln/detail/cve-2026-111497) | Brotli: 1.0.3, <1.0.10, 1.1.0, <1.1.1, 1.2.0, <1.2.1 | |
