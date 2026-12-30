<p align="center"><img src="images/banner-en.png" alt="HiTechCloud Cloud Server for ClientExec"></p>

# HiTechCloud Cloud Server for ClientExec: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

ClientExec server plugin that sells HiTechCloud Cloud Server from your own store.

Download: [PowerPoint](hitechcloud-clientexec-cloudserver-en.pptx) · [PDF](hitechcloud-clientexec-cloudserver-en.pdf)

## Sell cloud servers from the panel you already run

| Before | With this project |
| --- | --- |
| A paid cloud server waits until staff order it in another portal | Create places the order and pays it from your credit |
| A failed payment can turn into a second order | The service ID is stored first; PayUpstreamInvoice settles it later |
| Trying a new integration means paying for real services | A yes/no switch sends every call to the OTE sandbox |

## What the ClientExec plugin does

<img src="images/features-en.png" alt="Create from ClientExec; What you can sell; Renewal by action; Pay an open invoice; Real suspension; Upgrade and delete">

## From paid invoice to a running server

<img src="images/flow-en.png" alt="Create → Order and store ID → Credit payment → Later renewals">

## What the plugin is made of

| Part | What it does |
| --- | --- |
| PluginHitechcloudcloudserver.php | Plugin class of the Cloud Server group |
| Server settings | Encrypted API token, OTE sandbox switch, pay with credit, test connection |
| Package settings | HiTechCloud product id, billing cycle, config options JSON, suspension mode |
| hitechcloud-clientexec-core | BaseServerPlugin with all the logic, bundled in vendor/ |

## Install on ClientExec

1. Extract the release zip into plugins/server/
2. Add a server with this plugin, token and OTE sandbox on
3. Set the HiTechCloud product id and cycle in each product

```bash
cd /path/to/clientexec
unzip hitechcloud-clientexec-cloudserver-vX.Y.Z.zip \
  -d plugins/server/

# Settings > Products > Servers > add server
#   plugin: HiTechCloud Cloud Server
#   API token: hbuat_...
#   OTE sandbox: yes
```

## Check these before you sell

- **Not run in a real ClientExec yet.** No licence was available. API calls ran on OTE; the ClientExec side has unit tests with stubs. Try staging first
- **Renewal is not automatic.** ClientExec has no renewal hook for server plugins: run RenewUpstream or automate it
- **No product import.** Products are created by hand: ClientExec documents no API for that. Needs ClientExec 6.x and PHP 8.1+
- **VM calls not simulated on OTE.** Suspend was answered with 501 ote_not_simulated and reported as an error; it is not verified on production

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechcloud-clientexec-cloudserver-en.pdf)
