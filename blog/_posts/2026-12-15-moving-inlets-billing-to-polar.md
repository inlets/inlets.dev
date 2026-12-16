---
layout: post
title: "Inlets subscriptions are moving to Polar"
description: "Inlets billing is moving from Lemon Squeezy to Polar, and existing Inlets Pro and Inlets Uplink installations will need an update."
author: Han Verstraete
author_img: welteki
image: /images/2026-12-polar-migration/background.png
image_alt: Inlets subscriptions are moving from Lemon Squeezy to Polar.
tags: inlets billing polar
category: release
date: 2026-12-15
---

We are moving Inlets subscription billing from [Lemon Squeezy](https://www.lemonsqueezy.com/) to [Polar](https://polar.sh/). [Lemon Squeezy is winding down](https://www.lemonsqueezy.com/blog/saying-goodbye-to-lemon-squeezy) and will stop processing payments on 31 March 2027. In this post, we'll cover the steps needed to migrate existing Inlets Pro and Inlets Uplink installations.

The move to Polar requires changes to how Inlets validates licenses. Existing Inlets Pro and Inlets Uplink installations need to be updated to continue working after Lemon Squeezy shuts down.

We recommend you start planning updating your installations as soon as possible to avoid disruption.

## What do I need to update?

Subscriptions will move to Polar automatically, with no further action required beyond updating your installation.

After the update, Inlets will validate your license through `api.openfaas.com`. If your installation is behind a firewall or proxy, you need to allow access to this domain.

Follow the update instructions for your Inlets product:

- [Inlets Pro Personal and Commercial](#update-inlets-pro)
- [Inlets Uplink](#update-inlets-uplink)

When automatic migration is not possible, payment details may need to be entered again or a replacement license key may be required. In this case, we will reach out to you over email with further instructions.

## New subscriptions and installations

New subscriptions are already processed through Polar. If you're buying your first Inlets subscription or an additional license, the checkout and installation process remains unchanged.

Choose a plan on the [pricing page](/pricing/) and follow the installation instructions for your product:

- [Inlets Pro getting started guide](https://docs.inlets.dev/#getting-started)
- [Inlets Uplink installation guide](https://docs.inlets.dev/uplink/installation/)

## Update Inlets Pro

For Inlets Pro Personal and Commercial subscriptions, update all tunnel servers and clients to inlets-pro version 0.12.3 or later.

Restarting a tunnel process will interrupt active connections, so plan the update accordingly.

1. Check your current version with inlets-pro version.
2. Download the latest binary for your platform from the [releases page](https://github.com/inlets/inlets-pro/releases)
3. Replace the existing binary and restart the process or service
4. Run inlets-pro version to verify the update.

For container installations, update the image tag to 0.12.3 or later and redeploy.

### Servers created with inletsctl

If you used inletsctl to provision your tunnel server, you can update it in place without recreating the VM.

Connect to the server over SSH, replace the binary at `/usr/local/bin/inlets-pro` with version 0.12.3 or later, then restart the service:

```bash
sudo systemctl restart inlets-pro
```

Verify the installed version and check that the service is running:

```bash
inlets-pro version
sudo systemctl status inlets-pro
```

Alternatively, you can [create a new tunnel server](https://docs.inlets.dev/reference/inletsctl/#the-create-command) using `--inlets-version 0.12.3` or a later version. Remember to update your DNS records and client configuration if the server IP or authentication token changes.

## Update Inlets Uplink

Upgrading with Helm is recommended if you're running Inlets Uplink chart version `0.5.0` or later. Check your chart version with:

```bash
helm list --namespace inlets
```

Chart `0.5.0` changed the default ingress class from NGINX to Traefik. If you're upgrading from an earlier version and want to keep NGINX, [update your ingress settings](https://docs.inlets.dev/uplink/installation/#ingress-nginx) first.

If you're not ready to upgrade the chart, you can [patch the operator directly](#patch-with-kubectl). Both methods update the operator and its managed tunnel servers.

### Upgrade with Helm (recommended)

If you're running Inlets Uplink chart version `0.5.0` or later, upgrade to the latest chart using your existing `values.yaml` file.

Before upgrading, check these settings in that file:

- If you've pinned `inletsVersion`, set it to `0.12.3` or later. Otherwise, leave it unset so future chart upgrades can update `inlets-pro` for you.
- If you've pinned `operator.image`, set it to `ghcr.io/openfaasltd/uplink-operator:0.4.66`. Otherwise, leave it unset to use the chart default.

Run the upgrade with your existing values file:

```bash
helm upgrade inlets-uplink \
  oci://ghcr.io/openfaasltd/inlets-uplink-provider \
  --namespace inlets \
  --values ./values.yaml
```

### Patch with kubectl

Patch the operator Deployment without upgrading the chart:

```bash
export OPERATOR_VERSION=0.4.66
export INLETS_VERSION=0.12.3

kubectl -n inlets patch deployment uplink-operator --type=json -p="[
  {\"op\":\"replace\",\"path\":\"/spec/template/spec/containers/0/image\",\"value\":\"ghcr.io/openfaasltd/uplink-operator:${OPERATOR_VERSION}\"},
  {\"op\":\"replace\",\"path\":\"/spec/template/spec/containers/0/command/2\",\"value\":\"-inlets-version=${INLETS_VERSION}\"}
]"

kubectl -n inlets rollout status deployment/uplink-operator
```

A later Helm upgrade may overwrite this patch. Check both versions before upgrading again.

### Update Uplink clients

Existing Uplink clients remain compatible and will reconnect automatically once the tunnel servers have been updated.

To ensure clients support all available features, we recommend updating them as well to match the `inlets-pro` version running on your tunnel servers.

## Frequently asked questions

**Why are Inlets subscriptions moving to Polar?**

We're moving Inlets billing to Polar because Lemon Squeezy is winding down and will stop processing payments on 31 March 2027. The move changes how Inlets validates licenses, which is why existing installations need an update.

**Do I need to sign up again or replace my license key?**

In most cases, your subscription will move to Polar automatically and you can keep using your existing license key. We'll email you if you need to re-enter your payment details or replace your key.

**When should I update my installation?**

Update as soon as possible, ahead of the Lemon Squeezy shutdown on 31 March 2027. Older versions won't be able to validate your license after the shutdown.

**Do I need to update both ends of each tunnel?**

For [Inlets Pro](#update-inlets-pro), update every server and client to `0.12.3` or later. For [Inlets Uplink](#update-inlets-uplink), updating the operator also updates the servers it manages. Existing Uplink clients can reconnect without an update, but we recommend running the same version of `inlets-pro` on clients and servers.

**Will the update interrupt active connections?**

Yes. Restarting a tunnel process breaks active connections, so schedule the update for a quiet period. Uplink clients will reconnect automatically once the servers are back online.

## Support

For questions or assistance, contact [OpenFaaS support](mailto:support@openfaas.com).
