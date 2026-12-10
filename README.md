BOSH Toolbelt
=============

**Toolbelt** is an add-on BOSH release that provides a set of
packages that are indispensible in troubleshooting and diagnosing
issues on BOSH deployments.

Yes, yes, conventional wisdom holds that you ought not be SSHing
into your BOSH VMs to do things, but when systems break down,
on-box troubleshooting is often the fastest way to cut through to
the heart of the issue.

But first, you need a Toolbelt.

Toolbelt is tested on the Ubuntu Jammy (22.04), Noble (24.04) and
Resolute (26.04) stemcells.


Using the Toolbelt
------------------

To outfit your BOSH VMs with awesome tools, first upload Toolbelt
to your BOSH director:

    bosh -e my-director upload-release https://bosh.io/d/github.com/cloudfoundry-community/toolbelt-boshrelease

Then, add the desired `toolbelt-*` templates to your releases:

    instance_groups:
      - name: my-job
        jobs:
        - { release: toolbelt, name: toolbelt }
        - { release: toolbelt, name: toolbelt-quick }
    releases:
      - name: toolbelt
        version: latest

Or if you're looking to use `toolbelt` as a BOSH `add-on` via `runtime-config`:

    addons:
    - name: toolbelt
      jobs:
      - name: toolbelt
        release: toolbelt
      - name: toolbelt-quick
        release: toolbelt
    releases:
    - name: toolbelt
      url: https://bosh.io/d/github.com/cloudfoundry-community/toolbelt-boshrelease?v=4.1.0
      version: 4.1.0

The `toolbelt` job sets up all users (present and future) on the
box to source in the appropriate `$PATH`, and `$LD_LIBRARY_PATH`
environment variables, as well as a colorized prompt that shows
you which deployment you are on, what job type, and which
instance.

The `toolbelt-quick` job pulls in a small subset of useful
packages, tuned for a good utility-to-compile-time ratio (hence
the 'quick').


Tools On The Belt
-----------------

The following `toolbelt-*` jobs exist:

- `toolbelt-boss` - The Blacksmith CLI, [boss][boss]
- `toolbelt-cf` - The Cloud Foundry CLI, [cf][cf] (ships cf7 7.8.0 and cf8 8.19.0; `cf` symlinks to cf8)
- `toolbelt-cfdot` - This diego tool now ships with the diego bosh release [cfdot][cfdot].  [cfdot usage documentation][cfdot-usage].
- `toolbelt-gaol` - [A CLI for Garden][gaol] (DEPRECATED: unmaintained since 2018)
- `toolbelt-jq` - [jq][jq], it's sed for JSON.
- `toolbelt-mysql-client` - The [MariaDB CLI][mysql] (11.8).
- `toolbelt-nats` - The [NATS CLI][nats], for interacting with a NATS messagebus.
- `toolbelt-netsniff-ng` - The excellent [netsniff-ng][netsniff-ng] suite of networking diagnostics tools:
  netsniff-ng, trafgen, mausezahn, curvetun, bpfc and ifpps (flowtop and
  astraceroute need libGeoIP, which is not included).  **LONG COMPILE TIMES**
- `toolbelt-nload` - [nload][nload] Displays the current network usage
- `toolbelt-nmap` - Network exploration tool and security scanner, [nmap][nmap].
- `toolbelt-openbao` - The [OpenBao CLI][openbao] (`bao`), the open-source fork of Vault.
- `toolbelt-psql` - The [PostgreSQL CLI][psql] (ships psql16 16.16 and psql18 18.7; `psql` symlinks to psql16).
- `toolbelt-redis` - The [Redis CLI][redis] (7.2).
- `toolbelt-safe` - [safe][safe] is an alternate client for Vault.
- `toolbelt-screen` - [screen][screen] Screen is a full-screen window manager that multiplexes a physical terminal between several processes.
- `toolbelt-spruce` - [Spruce][spruce] is a YAML templating tool. `spruce` runs
  [graft][graft], a spruce-compatible fork; the original is `spruce-orig`.
  Set the `toolbelt.spruce` property to `spruce` (or run
  `sudo spruce-select spruce`) to make `spruce` run the original again.
- `toolbelt-tcptrace` - Colorized tcpdump packet captures.
- `toolbelt-tree` - Produce tree-based directory listings.
- `toolbelt-tshark` - Terminal-mode [Wireshark][tshark], for analyzing network protocols at a higher level.  **LONG COMPILE TIMES**
- `toolbelt-valkey` - The [Valkey CLI][valkey], the open-source fork of Redis.
- `toolbelt-vault` - The [Vault CLI][vault], from Hashicorp (1.14).

There are some special _meta_-packages that provide subsets of the
above tools, as groups:

- `toolbelt-everything` - Everything except netsniff-ng; add the
  `toolbelt-netsniff-ng` job as well if you want it.
- `toolbelt-quick` - Pre-built binaries plus the Redis CLI: no tshark,
  netsniff-ng or database clients.


Compilation Times
-----------------

Some packages build from source and take significant time on first
deploy. Measured on a vSphere compilation VM, once per stemcell (Jammy,
Noble and Resolute):

| Package               | Compile time |
|-----------------------|--------------|
| toolbelt-tshark       | 31-38 min    |
| toolbelt-netsniff-ng  | 11-14 min    |
| toolbelt-mysql-client | 10-14 min    |
| toolbelt-psql         | 9-12 min     |
| toolbelt-nmap         | 5-6 min      |
| toolbelt-valkey       | 4-5 min      |
| toolbelt-redis        | 4 min        |
| toolbelt-screen       | 2-3 min      |

nload and tree also build from source, in a minute or two. The
packages that install pre-built binaries (boss, cf, gaol, jq, nats,
openbao, safe, spruce, tcptrace, vault) take a minute or two each,
mostly VM startup. BOSH caches compiled packages, so later deploys
reuse them until the package changes.


Trying it out
-------------

With the release uploaded (above), `manifests/toolbelt.yml` deploys
two Jammy VMs: one with `toolbelt-everything` and one with
`toolbelt-quick`:

    git clone https://github.com/cloudfoundry-community/toolbelt-boshrelease
    cd toolbelt-boshrelease
    bosh -e my-director -d toolbelt deploy manifests/toolbelt.yml

Then, you can `bosh ssh` and see what it is like using Toolbelt!


Development and Releases
------------------------

Work lands on the `develop` branch through pull requests; `main`
holds what has been released. `make help` lists the targets.

- **Testflight.** Every push to `develop` runs the `testflight` job
  in the Concourse pipeline (`ci/`): it builds a dev release, deploys
  `ci/manifest.yml` on the Jammy, Noble and Resolute stemcells, and
  tears it down. `make testflight` does the same against the BOSH
  director in your environment.
- **Release candidates.** The `rc` job (or `make release rc`) cuts a
  tagged GitHub prerelease from `develop`.
- **Final releases.** Merge `develop` into `main` with a merge commit,
  then run the `final` job (or `make release final` on `main`). The
  `final` job runs only once `main`'s tree has passed testflight. The
  `*-skip-testflight` jobs cut the same releases without that check,
  and the release notes say so.
- **Release notes.** Each change adds a file to `changelog.d/`; the
  notes are assembled from those files and the pipeline's blob bump
  commits.
- **Blob bumps.** The blob jobs (`spruce`, `graft`, `boss`, `safe`,
  `jq`, `openbao`, `nats` and `cf8`) watch those projects' GitHub
  releases and commit each new binary to `develop`, where testflight
  then tests it. The tools built from source, and cf7 and vault, are
  bumped by hand. If a blob job fails because a release had no files
  attached when Concourse first fetched it, clear that resource's cache
  (`fly -t <target> clear-resource-cache -r toolbelt-boshrelease/<job>`)
  and run the job again; a plain re-run reuses the empty fetch.
- **Pipeline.** `ci/settings.yml` holds this release's settings and
  `ci/pipeline.yml` the shared structure; `ci/repipe` merges them and
  sets the pipeline. `CONCOURSE_TARGET=<target> ci/repipe` also merges
  `ci/settings-<target>.yml` over them, and `FLY=<command>` names a
  `fly` that matches that Concourse's version.
- **Second testflight.** `ci/settings-fw-pipes-td.yml` sets a
  testflight-only copy on the `thunderdome` team of
  pipes.fivetwenty.io (`CONCOURSE_TARGET=fw-pipes-td FLY=fly8
  ci/repipe`). It deploys on a Proxmox BOSH director with the
  OpenStack KVM stemcells, needs no write access to this repository,
  and records nothing: `final` checks only the testflight results of
  the main pipeline.


[boss]:        https://github.com/blacksmith-community/boss
[cf]:          https://github.com/cloudfoundry/cli
[cfdot]:       https://github.com/cloudfoundry/diego-release
[cfdot-usage]: https://github.com/cloudfoundry/diego-release/blob/develop/docs/040-cfdot-setup.md
[gaol]:        https://github.com/contraband/gaol
[jq]:          https://jqlang.github.io/jq/
[mysql]:       https://mariadb.org/
[nats]:        https://github.com/nats-io/natscli
[netsniff-ng]: http://netsniff-ng.org/
[nload]:       http://www.roland-riegel.de/nload/
[nmap]:        https://nmap.org/
[openbao]:     https://openbao.org/
[psql]:        https://www.postgresql.org/
[redis]:       https://redis.io/
[safe]:        https://github.com/cloudfoundry-community/safe
[screen]:      https://www.gnu.org/software/screen/
[spruce]:      https://github.com/geofffranks/spruce
[graft]:       https://github.com/fivetwenty-io/graft
[tshark]:      https://www.wireshark.org/
[valkey]:      https://valkey.io/
[vault]:       https://www.vaultproject.io/
