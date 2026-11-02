# CSCS Firecrest hackathon

## Goal

The participation to the hackathon will accelerate the work on enabling remote control and monitoring of Sirocco workflows (standalone engine) through Firecrest. Not only as a nice to have feature for end users but also to facilitate testing of supported configurations on the CWP and maybe the testing of the standalone orchestrator in the Sirocco CI itself.

Eventually CLI commands should be able to target a remote config dir like
```shell
sirocco stviz santis:/path/to/config
```

## Firecrest interface

### checking and monitoring

Those commands would retrieve the status and then execute locally.

Questions:

- Where to retrieve? tmp dir?

Firecrest interface:

- retrieve status

### starting / restarting

```shell
sirocco start santis:/path/to/config [--config-from path/to/local/config]
```

Firecrest interface:

- potentially push the config dir
- launch a SLURM job encapsulating `sirocco [re]start`

### stopping

Firecrest interface:

- submit a SLURM job encapsulating `sirocco stop /path/to/config`

## Workflows CI

Implement
```shell
sirocco start --monitor
```
that
- continuously dumps sirocco.log to local `stdout`
- only exits upon workflow termination with corresponding 0/1 exit code
