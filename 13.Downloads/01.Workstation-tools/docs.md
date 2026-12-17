---
title: Workstation tools
taxonomy:
    category: docs
markdown:
    extra: true
process:
    twig: true
---

# Workstation tools

## Set up the APT repository

Right now we support two package repositories: `workstation-tools` and `device-components`.

Workstation tools repo contains:
* mender-artifact
* mender-cli
* mender-docker-compose-generator

!!! If you want the bleeding edge version of software, you can use our
!!! `experimental` repository by replacing `stable` with `experimental` in
!!! the above command. Do not use the `experimental` repository in production
!!! as these releases are not fully tested.

<!--AUTOVERSION: "Mender %"/ignore -->
!!! As of Mender 3.2.1 we deprecated the previous stable repository and stopped updating it. As of Mender 3.3 we removed it.

!!! With APT repo method, you will always install the latest released Mender components. If you need to install a specific version,
!!! or you want to stick to a specific minor release (e.g., to the latest LTS version), you can manually download the
!!! Debian packages from the [workstation tools repository](https://downloads.mender.io/repos/workstation-tools/pool/main).

<!-- AUTOMATION: execute=DEBIAN_FRONTEND=noninteractive apt-get install -y tzdata -->

1. Update the `apt` package index and install required dependencies.

    ```bash
    sudo apt-get update
    sudo apt-get install --assume-yes \
    		apt-transport-https \
    		ca-certificates \
    		curl \
    		gnupg \
            jq
    ```

2. Add the official Mender GPG key to your trusted `apt` keychain:

    ```bash
    curl -fsSL https://downloads.mender.io/repos/debian/gpg | sudo tee /etc/apt/trusted.gpg.d/mender.asc
    ```

    Inspect the GPG key fingerprint and verify that it matches
    `E6C8 5734 5575 F921 8396  5662 2407 2B80 A1B2 9B00`.

    <!--AUTOMATION: ignore -->
    ```bash
    gpg --show-keys --with-fingerprint /etc/apt/trusted.gpg.d/mender.asc
    ```
    ```
    pub   rsa3072 2020-11-13 [SC] [expires: 2028-09-14]
          E6C8 5734 5575 F921 8396  5662 2407 2B80 A1B2 9B00
    uid                      Mender Team <mender@northern.tech>
    sub   rsa3072 2020-11-13 [E] [expires: 2028-09-14]
    ```

3. Add the Mender repository to your sources list by selecting the architecture
matching your device.

    First, in order to make sure that there are no mender sources in
    '/etc/apt/sources.list' lingering from a previous install, run

    <!--AUTOMATION: ignore -->
    ```bash
    sudo sed -i.bak -e "\,https://downloads.mender.io/repos/workstation-tools,d" /etc/apt/sources.list
    ```

    Then add the sources according to your Linux distribution

    !!! For Raspberry OS, use Debian distributions. To know which version is your device running,
    !!! do `(. /etc/os-release && echo $VERSION_CODENAME)`

    [ui-tabs position="top-left" active="0" theme="lite" ]
    [ui-tab title="Debian 13"]
    <!--AUTOMATION: ignore -->
    ```bash
    echo "deb [arch=$(dpkg --print-architecture)] https://downloads.mender.io/repos/workstation-tools debian/trixie/stable main" \
     | sudo tee /etc/apt/sources.list.d/mender.list
    ```
    [/ui-tab]
    [ui-tab title="Debian 12"]
    <!--AUTOMATION: ignore -->
    ```bash
    echo "deb [arch=$(dpkg --print-architecture)] https://downloads.mender.io/repos/workstation-tools debian/bookworm/stable main" \
     | sudo tee /etc/apt/sources.list.d/mender.list
    ```
    [/ui-tab]
    [ui-tab title="Ubuntu 26.04"]
    <!--AUTOMATION: ignore -->
    ```bash
    echo "deb [arch=$(dpkg --print-architecture)] https://downloads.mender.io/repos/workstation-tools ubuntu/resolute/stable main" \
     | sudo tee /etc/apt/sources.list.d/mender.list
    ```
    [/ui-tab]
    [ui-tab title="Ubuntu 24.04"]
    <!--AUTOMATION: ignore -->
    ```bash
    echo "deb [arch=$(dpkg --print-architecture)] https://downloads.mender.io/repos/workstation-tools ubuntu/noble/stable main" \
     | sudo tee /etc/apt/sources.list.d/mender.list
    ```
    [/ui-tab]
    [/ui-tabs]


## mender-artifact

The `mender-artifact` utility is used to work with Mender Artifacts,
which are files with the `.mender` suffix and contain software to be deployed.
See [Artifact creation](../../09.Artifact-creation/chapter.md) for more information on how to
use this utility.

### Install using the APT repository

`mender-artifact` is available in the APT repository.
Follow the steps in [Set up the APT repository](#set-up-the-apt-repository) chapter to enable the repository and install `mender-artifact`.

Update the package index and install the Mender Artifact:

<!--AUTOMATION: ignore -->
```bash
sudo apt-get update
sudo apt-get install mender-artifact
```
<!-- AUTOMATION: execute=apt-get update -->
<!-- AUTOMATION: execute=DEBIAN_FRONTEND=noninteractive apt-get install -y mender-client4 -->

!!! For troubleshooting common issues with workstation tools, see [Workstation Tools Troubleshooting](../../301.Troubleshoot/05.Workstation-Tools/docs.md).

### Mac OS X

Use `brew` to install `mender-artifact` from [the Homebrew repository](https://brew.sh/):

<!--AUTOMATION: ignore -->
```bash
brew install mender-artifact
```

! Note that using `mender-artifact` on MacOS with disk image files (e.g.: `*.sdimg`,
! `*.img`, or others holding the storage partitions) has limited functionality. Commands
! like `mender-artifact cat` or `mender-artifact cp` will not work due to lack of support
! for certain utilities on the Mac platform.


!!! `mender-artifact` binary is shipped also in [mender-ci-tools Docker image](https://hub.docker.com/r/mendersoftware/mender-ci-tools). More information [here](../../09.Artifact-creation/12.CI-CD/docs.md#mender-ci-workflows-docker-image).


## mender-cli

The `mender-cli` utility enables an easy interface to key use cases
of the Mender Server API, such as uploading a Mender Artifact, from
the command line. See [Server integration](../../11.Server-integration/chapter.md) for
more information.

### Install using the APT repository

`mender-cli` is available in the APT repository.
Follow the steps in [Set up the APT repository](#set-up-the-apt-repository) chapter to enable the repository and install `mender-cli`.

Update the package index and install the Mender CLI:

<!--AUTOMATION: ignore -->
```bash
sudo apt-get update
sudo apt-get install mender-cli
```
<!-- AUTOMATION: execute=apt-get update -->
<!-- AUTOMATION: execute=DEBIAN_FRONTEND=noninteractive apt-get install -y mender-client4 -->

### Mac OS X

Use `brew` to install `mender-cli` from [the Homebrew repository](https://brew.sh/):

<!--AUTOMATION: ignore -->
```bash
brew install mender-cli
```

!!! `mender-cli` binary is shipped also in [Docker image](https://hub.docker.com/r/mendersoftware/mender-ci-tools). More information [here](../../09.Artifact-creation/12.CI-CD/docs.md#mender-ci-workflows-docker-image).




## mender-docker-compose-generator

The `mender-docker-compose-generator` package provides the `gen_docker-compose`
Artifact generator, used to create docker-compose Artifacts.
See [Create a docker-compose update Artifact](../../09.Artifact-creation/05.Create-a-docker-compose-update-Artifact/docs.md)
for more information on how to use it.

### Install using the APT repository

`mender-docker-compose-generator` is available in the APT repository.
Follow the steps in [Set up the APT repository](#set-up-the-apt-repository) chapter to enable the repository and install `mender-docker-compose-generator`.

Update the package index and install the docker-compose Artifact generator:

<!--AUTOMATION: ignore -->
```bash
sudo apt-get update
sudo apt-get install mender-docker-compose-generator
```


## mender-binary-delta-generator

The `mender-binary-delta-generator` package provides an Artifact generator of
the same name, used to create mender-binary-delta Artifacts. See
[Create a Delta update Artifact](../../09.Artifact-creation/06.Create-a-Delta-update-Artifact/docs.md)
for more information on how to use it.

!!! Downloading `mender-binary-delta-generator` requires access to hosted
!!! Mender *Trial*, *Professional*, *Enterprise* or *on-premise Mender Enterprise*.

The `mender-binary-delta-generator` requires `mender-artifact` to create
Artifacts so first [Set up the workstation-tools APT
repository](#set-up-the-apt-repository).

Then you can download the `mender-binary-delta-generator` package with the
following steps:

[ui-tabs position="top-left" active="0" theme="lite" ]
[ui-tab title="hosted"]

[ui-tabs position="top-left" active="0" theme="lite" ]
[ui-tab title="Debian 13"]

[ui-tabs position="top-left" active="0" theme="lite" ]
[ui-tab title="armhf"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
HOSTED_MENDER_EMAIL=<your.email@example.com>
HOSTED_MENDER_PASSWORD=<yoursecurepassword>
```
And download it with:
<!--AUTOMATION: execute=HOSTED_MENDER_EMAIL="$HOSTED_MENDER_IO_USERNAME" -->
<!--AUTOMATION: execute=HOSTED_MENDER_PASSWORD="$HOSTED_MENDER_IO_PASSWORD" -->
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$HOSTED_MENDER_EMAIL" --password "$HOSTED_MENDER_PASSWORD" https://downloads.customer.mender.io/content/hosted/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bdebian%2Btrixie_armhf.deb
```
[/ui-tab]
[ui-tab title="arm64"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
HOSTED_MENDER_EMAIL=<your.email@example.com>
HOSTED_MENDER_PASSWORD=<yoursecurepassword>
```
And download it with:
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$HOSTED_MENDER_EMAIL" --password "$HOSTED_MENDER_PASSWORD" https://downloads.customer.mender.io/content/hosted/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bdebian%2Btrixie_arm64.deb
```
[/ui-tab]
[ui-tab title="amd64"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
HOSTED_MENDER_EMAIL=<your.email@example.com>
HOSTED_MENDER_PASSWORD=<yoursecurepassword>
```
And download it with:
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$HOSTED_MENDER_EMAIL" --password "$HOSTED_MENDER_PASSWORD" https://downloads.customer.mender.io/content/hosted/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bdebian%2Btrixie_amd64.deb
```
[/ui-tab]
[/ui-tabs]

[/ui-tab]
[ui-tab title="Debian 12"]

[ui-tabs position="top-left" active="0" theme="lite" ]
[ui-tab title="armhf"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
HOSTED_MENDER_EMAIL=<your.email@example.com>
HOSTED_MENDER_PASSWORD=<yoursecurepassword>
```
And download it with:
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$HOSTED_MENDER_EMAIL" --password "$HOSTED_MENDER_PASSWORD" https://downloads.customer.mender.io/content/hosted/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bdebian%2Bbookworm_armhf.deb
```
[/ui-tab]
[ui-tab title="arm64"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
HOSTED_MENDER_EMAIL=<your.email@example.com>
HOSTED_MENDER_PASSWORD=<yoursecurepassword>
```
And download it with:
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$HOSTED_MENDER_EMAIL" --password "$HOSTED_MENDER_PASSWORD" https://downloads.customer.mender.io/content/hosted/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bdebian%2Bbookworm_arm64.deb
```
[/ui-tab]
[ui-tab title="amd64"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
HOSTED_MENDER_EMAIL=<your.email@example.com>
HOSTED_MENDER_PASSWORD=<yoursecurepassword>
```
And download it with:
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$HOSTED_MENDER_EMAIL" --password "$HOSTED_MENDER_PASSWORD" https://downloads.customer.mender.io/content/hosted/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bdebian%2Bbookworm_amd64.deb
```
[/ui-tab]
[/ui-tabs]

[/ui-tab]
[ui-tab title="Ubuntu 26.04"]

[ui-tabs position="top-left" active="0" theme="lite" ]
[ui-tab title="armhf"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
HOSTED_MENDER_EMAIL=<your.email@example.com>
HOSTED_MENDER_PASSWORD=<yoursecurepassword>
```
And download it with:
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$HOSTED_MENDER_EMAIL" --password "$HOSTED_MENDER_PASSWORD" https://downloads.customer.mender.io/content/hosted/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bubuntu%2Bresolute_armhf.deb
```
[/ui-tab]
[ui-tab title="arm64"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
HOSTED_MENDER_EMAIL=<your.email@example.com>
HOSTED_MENDER_PASSWORD=<yoursecurepassword>
```
And download it with:
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$HOSTED_MENDER_EMAIL" --password "$HOSTED_MENDER_PASSWORD" https://downloads.customer.mender.io/content/hosted/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bubuntu%2Bresolute_arm64.deb
```
[/ui-tab]
[ui-tab title="amd64"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
HOSTED_MENDER_EMAIL=<your.email@example.com>
HOSTED_MENDER_PASSWORD=<yoursecurepassword>
```
And download it with:
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$HOSTED_MENDER_EMAIL" --password "$HOSTED_MENDER_PASSWORD" https://downloads.customer.mender.io/content/hosted/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bubuntu%2Bresolute_amd64.deb
```
[/ui-tab]
[/ui-tabs]

[/ui-tab]
[ui-tab title="Ubuntu 24.04"]

[ui-tabs position="top-left" active="0" theme="lite" ]
[ui-tab title="armhf"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
HOSTED_MENDER_EMAIL=<your.email@example.com>
HOSTED_MENDER_PASSWORD=<yoursecurepassword>
```
And download it with:
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$HOSTED_MENDER_EMAIL" --password "$HOSTED_MENDER_PASSWORD" https://downloads.customer.mender.io/content/hosted/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bubuntu%2Bnoble_armhf.deb
```
[/ui-tab]
[ui-tab title="arm64"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
HOSTED_MENDER_EMAIL=<your.email@example.com>
HOSTED_MENDER_PASSWORD=<yoursecurepassword>
```
And download it with:
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$HOSTED_MENDER_EMAIL" --password "$HOSTED_MENDER_PASSWORD" https://downloads.customer.mender.io/content/hosted/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bubuntu%2Bnoble_arm64.deb
```
[/ui-tab]
[ui-tab title="amd64"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
HOSTED_MENDER_EMAIL=<your.email@example.com>
HOSTED_MENDER_PASSWORD=<yoursecurepassword>
```
And download it with:
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$HOSTED_MENDER_EMAIL" --password "$HOSTED_MENDER_PASSWORD" https://downloads.customer.mender.io/content/hosted/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bubuntu%2Bnoble_amd64.deb
```
[/ui-tab]
[/ui-tabs]

[/ui-tab]

[/ui-tabs]

[/ui-tab]
[ui-tab title="enterprise"]

[ui-tabs position="top-left" active="0" theme="lite" ]
[ui-tab title="Debian 13"]

[ui-tabs position="top-left" active="0" theme="lite" ]
[ui-tab title="armhf"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
MENDER_ENTERPRISE_USER=<your.user>
MENDER_ENTERPRISE_PASSWORD=<yoursecurepassword>
```
And download it with:

<!--AUTOMATION: ignore -->
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$MENDER_ENTERPRISE_USER" --password "$MENDER_ENTERPRISE_PASSWORD" https://downloads.customer.mender.io/content/on-prem/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bdebian%2Btrixie_armhf.deb
```
[/ui-tab]
[ui-tab title="arm64"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
MENDER_ENTERPRISE_USER=<your.user>
MENDER_ENTERPRISE_PASSWORD=<yoursecurepassword>
```
And download it with:

<!--AUTOMATION: ignore -->
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$MENDER_ENTERPRISE_USER" --password "$MENDER_ENTERPRISE_PASSWORD" https://downloads.customer.mender.io/content/on-prem/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bdebian%2Btrixie_arm64.deb
```
[/ui-tab]
[ui-tab title="amd64"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
MENDER_ENTERPRISE_USER=<your.user>
MENDER_ENTERPRISE_PASSWORD=<yoursecurepassword>
```
And download it with:

<!--AUTOMATION: ignore -->
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$MENDER_ENTERPRISE_USER" --password "$MENDER_ENTERPRISE_PASSWORD" https://downloads.customer.mender.io/content/on-prem/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bdebian%2Btrixie_amd64.deb
```
[/ui-tab]
[/ui-tabs]

[/ui-tab]
[ui-tab title="Debian 12"]

[ui-tabs position="top-left" active="0" theme="lite" ]
[ui-tab title="armhf"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
MENDER_ENTERPRISE_USER=<your.user>
MENDER_ENTERPRISE_PASSWORD=<yoursecurepassword>
```
And download it with:

<!--AUTOMATION: ignore -->
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$MENDER_ENTERPRISE_USER" --password "$MENDER_ENTERPRISE_PASSWORD" https://downloads.customer.mender.io/content/on-prem/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bdebian%2Bbookworm_armhf.deb
```
[/ui-tab]
[ui-tab title="arm64"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
MENDER_ENTERPRISE_USER=<your.user>
MENDER_ENTERPRISE_PASSWORD=<yoursecurepassword>
```
And download it with:

<!--AUTOMATION: ignore -->
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$MENDER_ENTERPRISE_USER" --password "$MENDER_ENTERPRISE_PASSWORD" https://downloads.customer.mender.io/content/on-prem/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bdebian%2Bbookworm_arm64.deb
```
[/ui-tab]
[ui-tab title="amd64"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
MENDER_ENTERPRISE_USER=<your.user>
MENDER_ENTERPRISE_PASSWORD=<yoursecurepassword>
```
And download it with:

<!--AUTOMATION: ignore -->
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$MENDER_ENTERPRISE_USER" --password "$MENDER_ENTERPRISE_PASSWORD" https://downloads.customer.mender.io/content/on-prem/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bdebian%2Bbookworm_amd64.deb
```
[/ui-tab]
[/ui-tabs]

[/ui-tab]
[ui-tab title="Ubuntu 26.04"]

[ui-tabs position="top-left" active="0" theme="lite" ]
[ui-tab title="armhf"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
MENDER_ENTERPRISE_USER=<your.user>
MENDER_ENTERPRISE_PASSWORD=<yoursecurepassword>
```
And download it with:

<!--AUTOMATION: ignore -->
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$MENDER_ENTERPRISE_USER" --password "$MENDER_ENTERPRISE_PASSWORD" https://downloads.customer.mender.io/content/on-prem/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bubuntu%2Bresolute_armhf.deb
```
[/ui-tab]
[ui-tab title="arm64"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
MENDER_ENTERPRISE_USER=<your.user>
MENDER_ENTERPRISE_PASSWORD=<yoursecurepassword>
```
And download it with:

<!--AUTOMATION: ignore -->
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$MENDER_ENTERPRISE_USER" --password "$MENDER_ENTERPRISE_PASSWORD" https://downloads.customer.mender.io/content/on-prem/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bubuntu%2Bresolute_arm64.deb
```
[/ui-tab]
[ui-tab title="amd64"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
MENDER_ENTERPRISE_USER=<your.user>
MENDER_ENTERPRISE_PASSWORD=<yoursecurepassword>
```
And download it with:

<!--AUTOMATION: ignore -->
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$MENDER_ENTERPRISE_USER" --password "$MENDER_ENTERPRISE_PASSWORD" https://downloads.customer.mender.io/content/on-prem/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bubuntu%2Bresolute_amd64.deb
```
[/ui-tab]
[/ui-tabs]

[/ui-tab]
[ui-tab title="Ubuntu 24.04"]

[ui-tabs position="top-left" active="0" theme="lite" ]
[ui-tab title="armhf"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
MENDER_ENTERPRISE_USER=<your.user>
MENDER_ENTERPRISE_PASSWORD=<yoursecurepassword>
```
And download it with:

<!--AUTOMATION: ignore -->
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$MENDER_ENTERPRISE_USER" --password "$MENDER_ENTERPRISE_PASSWORD" https://downloads.customer.mender.io/content/on-prem/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bubuntu%2Bnoble_armhf.deb
```
[/ui-tab]
[ui-tab title="arm64"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
MENDER_ENTERPRISE_USER=<your.user>
MENDER_ENTERPRISE_PASSWORD=<yoursecurepassword>
```
And download it with:

<!--AUTOMATION: ignore -->
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$MENDER_ENTERPRISE_USER" --password "$MENDER_ENTERPRISE_PASSWORD" https://downloads.customer.mender.io/content/on-prem/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bubuntu%2Bnoble_arm64.deb
```
[/ui-tab]
[ui-tab title="amd64"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
MENDER_ENTERPRISE_USER=<your.user>
MENDER_ENTERPRISE_PASSWORD=<yoursecurepassword>
```
And download it with:

<!--AUTOMATION: ignore -->
<!--AUTOVERSION: "/mender-binary-delta-generator_%-1"/mender-binary-delta "/mender-binary-delta/debian/%/"/mender-binary-delta -->
```bash
wget --auth-no-challenge --user "$MENDER_ENTERPRISE_USER" --password "$MENDER_ENTERPRISE_PASSWORD" https://downloads.customer.mender.io/content/on-prem/mender-binary-delta/debian/1.6.1/mender-binary-delta-generator_1.6.1-1%2Bubuntu%2Bnoble_amd64.deb
```
[/ui-tab]
[/ui-tabs]

[/ui-tab]

[/ui-tabs]

[/ui-tab]
[/ui-tabs]

Finally, run the following command to install the package with:

<!--AUTOMATION: ignore -->
```bash
sudo apt install -y --fix-broken ./mender-binary-delta-generator*.deb
```


## mender-delta-docker-compose-generator

The `mender-delta-docker-compose-generator` package provides the
`gen_delta-docker-compose` Artifact generator, used to create
delta-docker-compose Artifacts. See
[Create a Delta docker-compose update Artifact](../../09.Artifact-creation/05.Create-a-docker-compose-update-Artifact/docs.md#create-a-delta-docker-compose-update-artifact)
for more information on how to use it.

!!! Downloading `mender-delta-docker-compose-generator` requires access to hosted
!!! Mender *Trial*, *Professional*, *Enterprise* or *on-premise Mender Enterprise*.

The `mender-delta-docker-compose-generator` requires `mender-artifact` to create
Artifacts so first [Set up the workstation-tools APT
repository](#set-up-the-apt-repository).

Then you can download the `mender-delta-docker-compose-generator` package with the
following steps:

[ui-tabs position="top-left" active="0" theme="lite" ]
[ui-tab title="hosted"]

[ui-tabs position="top-left" active="0" theme="lite" ]
[ui-tab title="Debian 13"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
HOSTED_MENDER_EMAIL=<your.email@example.com>
HOSTED_MENDER_PASSWORD=<yoursecurepassword>
```
And download it with:
<!--AUTOVERSION: "/mender-delta-docker-compose-generator_%-1"/mender-delta-container-modules "/mender-delta-container-modules/debian/%/"/mender-delta-container-modules -->
```bash
wget --auth-no-challenge --user "$HOSTED_MENDER_EMAIL" --password "$HOSTED_MENDER_PASSWORD" https://downloads.customer.mender.io/content/hosted/mender-delta-container-modules/debian/1.0.1/mender-delta-docker-compose-generator_1.0.1-1%2Bdebian%2Btrixie_all.deb
```

[/ui-tab]

[ui-tab title="Debian 12"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
HOSTED_MENDER_EMAIL=<your.email@example.com>
HOSTED_MENDER_PASSWORD=<yoursecurepassword>
```
And download it with:
<!--AUTOVERSION: "/mender-delta-docker-compose-generator_%-1"/mender-delta-container-modules "/mender-delta-container-modules/debian/%/"/mender-delta-container-modules -->
```bash
wget --auth-no-challenge --user "$HOSTED_MENDER_EMAIL" --password "$HOSTED_MENDER_PASSWORD" https://downloads.customer.mender.io/content/hosted/mender-delta-container-modules/debian/1.0.1/mender-delta-docker-compose-generator_1.0.1-1%2Bdebian%2Bbookworm_all.deb
```

[/ui-tab]

[ui-tab title="Ubuntu 26.04"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
HOSTED_MENDER_EMAIL=<your.email@example.com>
HOSTED_MENDER_PASSWORD=<yoursecurepassword>
```
And download it with:
<!--AUTOVERSION: "/mender-delta-docker-compose-generator_%-1"/mender-delta-container-modules "/mender-delta-container-modules/debian/%/"/mender-delta-container-modules -->
```bash
wget --auth-no-challenge --user "$HOSTED_MENDER_EMAIL" --password "$HOSTED_MENDER_PASSWORD" https://downloads.customer.mender.io/content/hosted/mender-delta-container-modules/debian/1.0.1/mender-delta-docker-compose-generator_1.0.1-1%2Bubuntu%2Bresolute_all.deb
```

[/ui-tab]

[ui-tab title="Ubuntu 24.04"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
HOSTED_MENDER_EMAIL=<your.email@example.com>
HOSTED_MENDER_PASSWORD=<yoursecurepassword>
```
And download it with:
<!--AUTOVERSION: "/mender-delta-docker-compose-generator_%-1"/mender-delta-container-modules "/mender-delta-container-modules/debian/%/"/mender-delta-container-modules -->
```bash
wget --auth-no-challenge --user "$HOSTED_MENDER_EMAIL" --password "$HOSTED_MENDER_PASSWORD" https://downloads.customer.mender.io/content/hosted/mender-delta-container-modules/debian/1.0.1/mender-delta-docker-compose-generator_1.0.1-1%2Bubuntu%2Bnoble_all.deb
```
[/ui-tab]
[/ui-tabs]
[/ui-tab]

[ui-tab title="enterprise"]

[ui-tabs position="top-left" active="0" theme="lite" ]
[ui-tab title="Debian 13"]

Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
MENDER_ENTERPRISE_USER=<your.user>
MENDER_ENTERPRISE_PASSWORD=<yoursecurepassword>
```
And download it with:

<!--AUTOMATION: ignore -->
<!--AUTOVERSION: "/mender-delta-docker-compose-generator_%-1"/mender-delta-container-modules "/mender-delta-container-modules/debian/%/"/mender-delta-container-modules -->
```bash
wget --auth-no-challenge --user "$MENDER_ENTERPRISE_USER" --password "$MENDER_ENTERPRISE_PASSWORD" https://downloads.customer.mender.io/content/on-prem/mender-delta-container-modules/debian/1.0.1/mender-delta-docker-compose-generator_1.0.1-1%2Bdebian%2Btrixie_all.deb
```

[/ui-tab]

[ui-tab title="Debian 12"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
MENDER_ENTERPRISE_USER=<your.user>
MENDER_ENTERPRISE_PASSWORD=<yoursecurepassword>
```
And download it with:

<!--AUTOMATION: ignore -->
<!--AUTOVERSION: "/mender-delta-docker-compose-generator_%-1"/mender-delta-container-modules "/mender-delta-container-modules/debian/%/"/mender-delta-container-modules -->
```bash
wget --auth-no-challenge --user "$MENDER_ENTERPRISE_USER" --password "$MENDER_ENTERPRISE_PASSWORD" https://downloads.customer.mender.io/content/on-prem/mender-delta-container-modules/debian/1.0.1/mender-delta-docker-compose-generator_1.0.1-1%2Bdebian%2Bbookworm_all.deb
```
[/ui-tab]

[ui-tab title="Ubuntu 26.04"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
MENDER_ENTERPRISE_USER=<your.user>
MENDER_ENTERPRISE_PASSWORD=<yoursecurepassword>
```
And download it with:

<!--Automation: ignore -->
<!--AUTOVERSION: "/mender-delta-docker-compose-generator_%-1"/mender-delta-container-modules "/mender-delta-container-modules/debian/%/"/mender-delta-container-modules -->
```bash
wget --auth-no-challenge --user "$MENDER_ENTERPRISE_USER" --password "$MENDER_ENTERPRISE_PASSWORD" https://downloads.customer.mender.io/content/on-prem/mender-delta-container-modules/debian/1.0.1/mender-delta-docker-compose-generator_1.0.1-1%2Bubuntu%2Bresolute_all.deb
```
[/ui-tab]

[ui-tab title="Ubuntu 24.04"]
Set the following variables with your credentials:
<!--AUTOMATION: ignore -->
```bash
MENDER_ENTERPRISE_USER=<your.user>
MENDER_ENTERPRISE_PASSWORD=<yoursecurepassword>
```
And download it with:

<!--AUTOMATION: ignore -->
<!--AUTOVERSION: "/mender-delta-docker-compose-generator_%-1"/mender-delta-container-modules "/mender-delta-container-modules/debian/%/"/mender-delta-container-modules -->
```bash
wget --auth-no-challenge --user "$MENDER_ENTERPRISE_USER" --password "$MENDER_ENTERPRISE_PASSWORD" https://downloads.customer.mender.io/content/on-prem/mender-delta-container-modules/debian/1.0.1/mender-delta-docker-compose-generator_1.0.1-1%2Bubuntu%2Bnoble_all.deb
```
[/ui-tab]
[/ui-tabs]

[/ui-tab]
[/ui-tabs]

Finally, run the following command to install the package with:

<!--AUTOMATION: ignore -->
```bash
sudo apt install -y --fix-broken ./mender-delta-docker-compose-generator*.deb
```
