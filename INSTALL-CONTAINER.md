# Installing DockIt in a Container

This file documents the steps to install DockIt on a Linux
host running podman using a remote NFS mount to host the DockIt
dataset.

## Device Setup (Ubuntu)

```
sudo apt update && sudo apt install nfs-common podman git
```

## NFS Export (nas2)

The container runs as the image's non-root user, uid 65532, which owns
nothing on the NAS. The export on nas2 maps every request to uid and gid
1000, which own the dataset, so DockIt reads and writes it as 1000. The
export needs both:

- `all_squash`: treat every client user, root included, as the anonymous user.
- `anonuid=1000,anongid=1000`: make the anonymous user 1000 instead of the
  default `nobody` (65534).

For example, in `/etc/exports` on nas2:
```
/nfs/dockit  ubu.lan(rw,sync,no_subtree_check,all_squash,anonuid=1000,anongid=1000)
```

Apply the change and check it on nas2. `exportfs -v` should show
`all_squash` and `anonuid=1000,anongid=1000` for `/nfs/dockit`:
```
sudo exportfs -ra
sudo exportfs -v
```

Then restart DockIt on its host:
```
sudo systemctl restart dockit.service
```

nas2's web UI can't set `anonuid` or `anongid`, so edit `/etc/exports` by
hand. Updating the NAS rewrites `/etc/exports` and puts the mapping back to
`anonuid=501`, after which DockIt reads and writes the share as the wrong
user. Saving NFS settings in the UI may do the same. After either, check
`exportfs -v` on nas2 and redo the edit above. If DockIt can't write its
dataset after a restart, check that first.

## Building

Check out github.com/pdutton/DockIt and build the container
from that directory:

```
git clone https://github.com/pdutton/DockIt.git && cd DockIt

VERSION=$(git describe --tags --always --dirty)
sudo podman build --build-arg VERSION=$VERSION -t dockit:$VERSION .
sudo podman tag dockit:$VERSION dockit:latest
```

TODO: Replace this with a docker hub location when available.

## Using Quadlets

Quadlets let you set everything up declaratively.

### Create a .volume Quadlet File

Create /etc/containers/systemd/dockit.volume:
```
[Volume]
VolumeName=dockit_volume
Driver=local
Type=nfs
Device=nas2.lan:/nfs/dockit
Options=nfsvers=3,rw
```

### Create a .container File

Create /etc/containers/systemd/dockit.container:
```
[Unit]
Description=DockIt container using NFS volume
After=network-online.target
Wants=network-online.target

[Container]
Image=localhost/dockit:latest
ContainerName=dockit
Volume=dockit.volume:/data
PublishPort=8080:8080
StopTimeout=15

[Service]
Restart=always

[Install]
WantedBy=multi-user.target
```

### Apply Changes

```
sudo systemctl daemon-reload
sudo systemctl restart dockit.service
sudo systemctl status dockit.service
```

### View Logs

Using podman:
```
sudo podman logs -f dockit
```

Using Journalctl:
```
sudo journalctl -u dockit.service -f
```


## Using Manual Podman

The old/deprecated way:

### Create a Volume Wrapping the NFS Share

```
sudo podman volume create \
    --driver local \
    --opt type=nfs \
    --opt o=nfsvers=3,rw \
    --opt device=nas2.lan:/nfs/dockit \
    dockit_volume

sudo podman volume inspect dockit_volume
```

### Start the Container

```
sudo podman run --rm -d \
    --name dockit \
    --volume dockit_volume:/data \
    --stop-timeout 15 \
    -p 8080:8080 \
    dockit:latest
```

### Stop the Container

```
sudo podman stop dockit
```

### Ensuring the Container Automatically Starts/Stops on Reboot

```
sudo podman generate systemd --name --new --files dockit
sudo mv container-dockit.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable container-dockit.service
sudo systemctl start container-dockit.service
sudo systemctl status container-dockit.service
```


