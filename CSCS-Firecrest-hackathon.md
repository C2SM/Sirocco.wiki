# CSCS Firecrest hackathon

## Goal

The participation to the hackathon will accelerate the work on enabling remote control and monitoring of Sirocco workflows (standalone engine) through Firecrest. Not only as a nice to have feature for end users but also to facilitate testing of supported configurations on the CWP and maybe the testing of the standalone orchestrator in the Sirocco CI itself.

Eventually CLI commands should be able to target a remote config dir like
```shell
sirocco stviz santis:/path/to/config
```

## Firecrest interface

### Local config

This will require a minimal local config, e.g. `.config/sirocco.yaml` (or other format) to store connection informations. Something like
```yaml
remote_control:
  santis:
    protocol: firecret
    key: path/to/firecrest/token  # is it needed or can it be purely a firecrest config (like ssh)?
  machine_bla:
    protocol: ssh  # ssh protocol to be added later
```

### checking and monitoring

commands: `verify`, `represent`, `visualize` and `stviz`

These commands would retrieve the status and then execute locally.

Questions:

- Where to retrieve? tmp dir?

Firecrest interface:

- retrieve status

### starting / restarting

commands: `start` and `restart`

```shell
sirocco start santis:/path/to/config [--config-from path/to/local/config]
```

Firecrest interface:

- potentially push the config dir
- launch a SLURM job encapsulating `sirocco [re]start`

### stopping

commands: `stop`

Firecrest interface:

- submit a SLURM job encapsulating `sirocco stop /path/to/config`

## Workflows CI

Implement
```shell
sirocco start --monitor
```
that
- continuously dumps sirocco.log to local `stdout` a la `tail -f` => needs to be designed during the hackathon
- only exits upon workflow termination with corresponding exit code
