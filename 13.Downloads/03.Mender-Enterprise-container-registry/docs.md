---
title: Mender Enterprise container registry
taxonomy:
    category: docs
markdown:
    extra: true
process:
    twig: true
---

The Enterprise container images of the Mender Server and the Mender Gateway are
available from the Mender Enterprise container registry. To pull them, you need
a hosted Mender account with access to the registry and a Personal Access Token.
The Open Source images on Docker Hub do not need credentials.

## Registry hosts

The registry runs in each hosted Mender region. Use the host of the region where
your hosted Mender account lives:

| Hosted Mender region           | Registry host                  |
| ------------------------------ | ------------------------------ |
| US (`hosted.mender.io`)        | `registry.hosted.mender.io`    |
| EU (`eu.hosted.mender.io`)     | `registry.eu.hosted.mender.io` |

Credentials from one region do not work on the registry of the other region.

The image paths are the same on every host, for example
`mender-server-enterprise/deployments` or `mendersoftware/mender-gateway`.

! `registry.mender.io` is an alias of `registry.hosted.mender.io` and accepts
! only US accounts. Use the host of your region explicitly.

## Get access

Access to the registry is part of your Mender Enterprise subscription:

| Images                                | Access required                   |
| ------------------------------------- | --------------------------------- |
| `mender-server-enterprise/*`          | Mender Enterprise                 |
| `mendersoftware/mender-gateway`       | Mender Gateway                    |

* If you use **hosted Mender**, use your existing account. Your organization
  must have the access listed above.
* If you use **Mender Enterprise on-premise**, Northern.tech creates a hosted
  Mender account for you. You use it only to access the registry and the paid
  components, not to manage devices.

To request access, or an evaluation account, email
[contact@mender.io](mailto:contact@mender.io).

## Create a Personal Access Token

The registry accepts your email address as the username and a
[Personal Access Token](../../11.Server-integration/01.Using-the-apis/docs.md#personal-access-tokens)
as the password. Your account password does not work on the registry.

1. Log in to hosted Mender:
   [hosted.mender.io](https://hosted.mender.io?target=_blank) or
   [eu.hosted.mender.io](https://eu.hosted.mender.io?target=_blank).
2. Open **My profile** and select **Generate a token** under
   **Personal access token management**.
3. Give the token a name and an expiration date, then copy its value.
   Hosted Mender does not show it again.

Store the token as a secret. A Personal Access Token carries all the
permissions of the user who created it, not only registry access. For automated
pulls, such as a Kubernetes cluster or a CI/CD pipeline, create the token with a
dedicated user instead of a personal one.

## Log in with Docker

Set the registry host of your region and your credentials:

```bash
export MENDER_REGISTRY="registry.hosted.mender.io"
export MENDER_REGISTRY_USERNAME="replace-with-your-email"
export MENDER_REGISTRY_PASSWORD="replace-with-your-personal-access-token"
```

For an EU account, set `MENDER_REGISTRY` to `registry.eu.hosted.mender.io`.

Log in and pull an image:

```bash
echo "${MENDER_REGISTRY_PASSWORD}" | docker login -u "${MENDER_REGISTRY_USERNAME}" --password-stdin "${MENDER_REGISTRY}"
docker pull "${MENDER_REGISTRY}/mender-server-enterprise/deployments:vX.Y.Z"
```

The registry is read-only: you can pull images, but not push them.

## Use the registry from Kubernetes

Create an image pull secret with the variables from the previous section:

```bash
kubectl create secret docker-registry my-mender-pull-secret \
  --docker-server="${MENDER_REGISTRY}" \
  --docker-username="${MENDER_REGISTRY_USERNAME}" \
  --docker-password="${MENDER_REGISTRY_PASSWORD}"
```

For the [Mender Helm chart](../../10.Server-installation/04.Production-installation-with-kubernetes/03.Mender-server/docs.md),
set the registry host and reference the secret in your `mender-values.yml` file:

```bash
cat <<-EOF >> mender-values.yml
default:
  image:
    registry: "${MENDER_REGISTRY}"
  imagePullSecrets:
    - name: my-mender-pull-secret
EOF
```

Kubernetes uses the secret every time a node pulls an image: when a pod starts,
is rescheduled, or scales out. Running pods keep working after the token
expires, but new ones fail with `ImagePullBackOff`. Replace the token before it
expires:

```bash
kubectl create secret docker-registry my-mender-pull-secret \
  --docker-server="${MENDER_REGISTRY}" \
  --docker-username="${MENDER_REGISTRY_USERNAME}" \
  --docker-password="${MENDER_REGISTRY_PASSWORD}" \
  --dry-run=client -o yaml | kubectl apply -f -
```

## Mirror the images

If you copy the images to your own registry, configure the mirroring tool with
the registry host of your region and the same credentials. The image digests are
the same on every registry host.

## Troubleshooting

| Symptom                                               | Cause                                                                                   |
| ----------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `docker login` fails with `unauthorized`              | Wrong email or token, token expired or revoked, or account of another region.           |
| `docker pull` fails with `denied` or `403 Forbidden`  | Your organization does not have access to these images. See [Get access](#get-access). |
| Errors with status `5xx`                              | The registry is temporarily unavailable. Retry later.                                   |

!! WARNING: Hosted Mender revokes all the Personal Access Tokens of an
!! organization when its [Mender plan](https://mender.io/pricing/plans?target=_blank)
!! or enabled add-ons change, and when the organization is suspended. After such
!! a change, create a new token and update every place that stores it, such as
!! your Kubernetes pull secrets and CI/CD variables.

## Credentials for registry.mender.io

Before the move to hosted Mender accounts, `registry.mender.io` used separate
credentials sent by Northern.tech. These credentials no longer work. Create a
Personal Access Token as described above, then update your pull secrets and
mirroring configuration with it and with the registry host of your region.
