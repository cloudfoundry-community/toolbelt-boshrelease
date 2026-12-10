[Chores]
- CI: a testflight-only copy of the pipeline runs on a second Concourse
  (the `thunderdome` team on pipes.fivetwenty.io) against a Proxmox BOSH
  director, so each change to `develop` is also tested on the OpenStack
  KVM stemcells. `ci/repipe` merges `ci/settings-<target>.yml` over
  `ci/settings.yml`, and `FLY` picks the `fly` binary.
