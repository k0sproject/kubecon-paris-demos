# kubecon-paris-demos
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fk0sproject%2Fkubecon-paris-demos.svg?type=shield)](https://app.fossa.com/projects/git%2Bgithub.com%2Fk0sproject%2Fkubecon-paris-demos?ref=badge_shield)

k0s related demos for KubeCon Paris 2024

## Preparation

Install [Multipass](https://multipass.run/) to run local VMs.

## Demo structure

All demos have been made "airgapped" but to prepare the airgapping we need to "build" the local file server in online mode.

```bash
cd file-server
./download.sh
./file-server
```


## License
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fk0sproject%2Fkubecon-paris-demos.svg?type=large)](https://app.fossa.com/projects/git%2Bgithub.com%2Fk0sproject%2Fkubecon-paris-demos?ref=badge_large)