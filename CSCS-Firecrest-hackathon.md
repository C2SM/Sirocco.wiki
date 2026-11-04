## Goal

The participation to the hackathon will accelerate the work on enabling remote control and monitoring of Sirocco workflows (standalone engine) through Firecrest. Not only as a nice to have feature for end users but also to facilitate testing of supported configurations on the CWP and maybe the testing of the standalone orchestrator in the Sirocco CI itself.

Eventually CLI commands should be able to target a remote config dir like
```shell
sirocco stviz santis:/path/to/config
```

## Firecrest interface

### Local config

This will require a minimal local config, e.g. `.config/sirocco/config.yaml` (or other format) to store connection informations. Something like
```yaml
remote_control:
  santis:
    protocol: firecrest
    consumer_key: XXX
    consumer_secret: YYY
  machine_bla:
    protocol: ssh  # ssh protocol to be added later
```

### Mirror config locally

- That should be fast => retrieve config dir to where command is ran from. Or this way as default and potentially an CLI argument
- Make sure to exclude `run`

### checking and monitoring

commands: `verify`, `represent`, `visualize` and `stviz`

These commands would retrieve the config dir and then execute locally.

Firecrest interface:

- retrieve config dir

### starting / restarting

commands: `start` and `restart`

```shell
sirocco start santis:/path/to/config [--config-from path/to/local/config]
```

Firecrest interface:

- potentially push the config dir
- launch a SLURM job encapsulating `sirocco [re]start /path/to/config`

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


## On hackathon day

sub-tasks to work on:
1. First batch
    - [x] function to split machine / config dir
    - [ ] local config (`.config/sirocco/config.yaml`) @mjaehn: [284](https://github.com/C2SM/Sirocco/pull/284)
    - [ ] function to retrieve the config dir excluding `run/**`except `run/state.yaml` state from the HPC @mikael
    - [ ] function to push the config dir to the HPC @mjaehn: [286](https://github.com/C2SM/Sirocco/pull/286)
    - [ ] function to wrap a sirocco command and submit job @matthieu: [288](https://github.com/C2SM/Sirocco/pull/288)

2. Second batch
    - [ ] monitor/check commands: `verify`, `represent`, `visualize`, `stviz`
    - [ ] control commands: `start`, `restart`, `stop`
    - [ ] potentially new command: `monitor`

3. sirocco-configs repo CI
    - [ ] design
