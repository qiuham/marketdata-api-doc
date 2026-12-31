---
api_type: reference
source_type: llms_txt
version: ''
scope: crypto
asset_class: prediction_market
domain: exchanges
provider: polymarket
provider_name: Polymarket
product: api
product_id: polymarket
source_url: 'https://docs.polymarket.com/trading/dublin-privatelink'
updated_at: 2026-12-31
---

# Dublin PrivateLink

> Request beta preview access to the production NEX trading API and WebSocket feeds over AWS PrivateLink from Dublin.

The Dublin PrivateLink beta preview gives you a private connection from AWS
Europe (Ireland), `eu-west-1`, to Polymarket's production NEX exchange. You
must create your VPC endpoint in Dublin. London (`eu-west-2`) is the service
region you select during setup.

> [!NOTE]
>
> During the beta preview, any eligible Polymarket user with an AWS VPC in Dublin
> can request access with no minimum trading volume. No identity verification
> (KYC) is required for Dublin PrivateLink access. We aim to allowlist your AWS
> account within 48 hours of receiving your request.
>
> Starting **January 14, 2027**, Dublin access requires Tier 0 eligibility.
> See [Rate Limits and Volume Tiers](https://docs.polymarket.com/trading/volume-tiers.md) for the
> thresholds and grace period.

## Latency From Dublin

| Connection | p50 | p99 |
| - | - | - |
| Public internet via Cloudflare | \~20–30 ms | \~50–240 ms |
| AWS PrivateLink | \~11–12 ms | \~12–14 ms |

These are estimated round-trip network latencies from AWS Dublin to London.
Actual latency varies.

## Request Access

[Request Dublin PrivateLink access](https://docs.google.com/forms/d/e/1FAIpQLSf_o1DVa6UC24OyPp23Hli_tIM6A67BsCkB8Jp9zYBSdYC9jA/viewform) with your firm name,
the email address associated with your Polymarket.com account, and the 12-digit
AWS account ID that will own the endpoint. We use that email to look up your
wallet address. Wait for confirmation that your AWS account has been
allowlisted before creating the endpoint.

## Set Up Your Connection

**1. Create an Interface VPC Endpoint**

In the AWS VPC console, switch to **Europe (Ireland)** (`eu-west-1`).
Open **Endpoints**, choose **Create endpoint**, and select **Endpoint
services that use NLBs and GWLBs**.

Enable **cross Region endpoint**, select **Europe (London)**
(`eu-west-2`) as the service region, and verify this service name:

```text theme={null}
com.amazonaws.vpce.eu-west-2.vpce-svc-0b13b4d5cc7186fd8
```

Select your Dublin VPC and subnets in at least two Availability Zones.
Use **IPv4**, leave **Private DNS** disabled, and choose a security group
that allows inbound TCP `443` from your trading clients.

The IAM identity creating the endpoint needs `vpce:AllowMultiRegion`
in addition to the usual endpoint permissions. If your account is subject to
an AWS Organizations service control policy, it must also permit this action.
See [AWS interface endpoint setup](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html).

**2. Get Your Endpoint Accepted**

Reply to your approval email with the endpoint ID (`vpce-…`). Wait for
Polymarket to accept it and for AWS to show the endpoint as **Available**. We
accept endpoints created in `eu-west-1`.

**3. Point DNS to Your Endpoint**

In Route 53, create a private hosted zone named
`nex-gateway.prod.defi.euw2.polymarket.sh` and associate it with your
VPC. At the zone apex, create an **A** alias record pointing to the
interface endpoint's **regional DNS name**.

Use `nex-gateway.prod.defi.euw2.polymarket.sh` in your client URLs so
TLS and HTTP routing see the correct hostname.

**4. Test the Connection**

From a client in the connected VPC, run:

```bash theme={null}
curl -fsS https://nex-gateway.prod.defi.euw2.polymarket.sh/ok
```

A working connection returns HTTP `200` with the body `OK`.

## Production Endpoints

| Service | URL |
| - | - |
| Trading API | `https://nex-gateway.prod.defi.euw2.polymarket.sh` |
| Market WebSocket | `wss://nex-gateway.prod.defi.euw2.polymarket.sh/ws/market` |
| User WebSocket | `wss://nex-gateway.prod.defi.euw2.polymarket.sh/ws/user` |

The AWS load balancer has a 350-second connection idle timeout. For both
WebSocket feeds, send a text frame containing `PING` every 10 seconds and expect
`PONG` in response.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
