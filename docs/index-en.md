# Tianji Compute Nest Deployment Guide

## About the Service

Tianji is an Apache-2.0 licensed, self-hosted data insight platform. It combines website analytics, uptime monitoring, server status monitoring, public status pages, telemetry, and short links in one console, with a built-in visitor map and OpenAPI. It suits indie developers and small teams that want a private deployment.

This Compute Nest service deploys Tianji on a single ECS instance. The ECS image already includes PostgreSQL and Docker Compose, and the first start runs the database migrations automatically.

The entry point is port 12345 of the instance public IP. The administrator username is `admin`; the initial random password is shown in the service instance outputs.

## Billing

Using this template to build a service does not incur charges. Deploying a service instance incurs resource costs:

- ECS instance (minimum 2 vCPU, 4 GiB memory)
- System disk (fixed at 200 GiB ESSD)
- Public bandwidth (fixed at 5 Mbps)

Both pay-as-you-go and subscription billing are supported. The estimated cost is shown before you confirm the order.

## RAM Permissions

If you create the service instance with a RAM user, attach the following policies to that user first.

| Policy | Purpose |
| --- | --- |
| AliyunECSFullAccess | Manage ECS resources |
| AliyunVPCFullAccess | Manage VPC resources |
| AliyunROSFullAccess | Manage ROS resources |
| AliyunComputeNestUserFullAccess | Manage Compute Nest user-side resources |

## Deployment Steps

1. Open the Compute Nest instance creation page, choose a region, and fill in the instance type and instance password. The public URL is optional and only used for absolute links in status pages and notifications. You can create a new VPC or use an existing VPC and vSwitch.

   [Deployment link](https://computenest.console.aliyun.com/service/instance/create/cn-hangzhou?type=user&ServiceId=service-115b48dd1ae34100b2de)

   ![Create service instance](create-instance.png)

2. Review the price, click **Next: Confirm Order**, accept the service agreement, and click **Create Now**.

3. Wait until the instance is deployed. Then open the **Outputs** section of the instance details and note `tianji_12345_url`, the administrator username, and `AdminPassword`.

4. Open the URL (`http://<public-IP>:12345`) and sign in as `admin` with the password from Outputs.

   ![Tianji console](app.png)

## First Use

### 1. Sign-in and administrator password

The upstream bootstrap creates a seed account `admin/admin`. The deployment script immediately rotates that default password to a random one and verifies that the old password no longer works. The final password is `AdminPassword` in the service instance outputs. To change it later, use the account settings in the top-right corner of the console.

### 2. Website analytics and uptime checks

Create a website in the console to get the tracking snippet; embed it in your pages to start collecting traffic data. Create a monitor with a target URL and check interval to probe availability and response time on a schedule. Links in probes and notifications prefer the public URL you set at deployment.

### 3. Server status and status pages

Generate a server token in the console and deploy the official agent on the hosts you want to monitor to report CPU, memory, and disk metrics. Status pages present availability to your users and can be published as needed.

### 4. Registration and login rate limiting

`ALLOW_REGISTER` is fixed to `false`; the registration endpoint is hidden from the OpenAPI documentation and cannot be called. Login rate limiting depends on Redis, which is not included in this deployment, so it stays off as in the upstream minimal setup. The administrator password is a 32-character random string, making brute force impractical. To enable rate limiting, run your own Redis and add `REDIS_URL` to `/opt/tianji/.env`, then restart.

### 5. Data persistence

All business data lives in PostgreSQL, with the database directory on the system disk at `/opt/tianji/db`. Container restarts or rebuilds keep the data; releasing the service instance deletes the system disk and everything on it, so back up that directory regularly.

### 6. Runtime settings

Edit `/opt/tianji/.env` on the instance and run:

```bash
cd /opt/tianji && docker compose up -d
```

## Parameters

| Parameter | Description | Default |
| --- | --- | --- |
| VpcOption | Create a new VPC or use an existing one | NewVPC |
| VpcCidrBlock | CIDR block of the new VPC | 192.168.0.0/16 |
| VSwitchCidrBlock | CIDR block of the new vSwitch | 192.168.1.0/24 |
| EcsInstanceType | ECS instance type (minimum 2 vCPU, 4 GiB) | Required |
| InstancePassword | ECS instance login password | Required |
| PublicUrl | Public URL (optional, used for status pages and notification links) | Empty |
| PayType | Billing type | PostPaid |
| ZoneId | Availability zone | Required |
| VpcId / VSwitchId | Existing VPC and vSwitch IDs (when using an existing VPC) | Empty |

## Outputs

| Output | Description |
| --- | --- |
| tianji_12345_url | Tianji URL (port 12345) |
| AdminUsername | Administrator username (`admin`) |
| AdminPassword | Random administrator password generated by rotation |
| PasswordRotationNote | Default password rotation details |
| PublicUrlNote | Purpose of the public URL and how to change it |
| RegisterNote | Registration switch details |
| RateLimitNote | Login rate limiting status |
| EgressNote | Outbound network behavior |
| DataPersistenceNote | Data locations and backup advice |
| NonOfficialNote | Relationship with the upstream project |
| LicenseNote | Licenses and third-party components |
| InstanceSpecNote | Instance sizing advice |

## Security Notes

- The service is exposed on port 12345 of the public IP; the template security group allows only that port. The administrator password is randomly generated, so store it safely.
- The instance makes outbound requests only after you configure them: uptime probe targets, AI gateway model endpoints, and external map tiles for the visitor map. IP geolocation uses the bundled offline GeoLite2 database and needs no outbound access.
- Registration is off by default. To allow self-registration, set `ALLOW_REGISTER` to `true` in `/opt/tianji/.env` and restart the containers, after assessing the risk.
- Browser-based probes (Puppeteer) can spike memory usage; choose a 4 GiB or larger instance type.
- This is a community edition packaged from the open-source Tianji project and has no affiliation with or endorsement from upstream msgbyte/tianji. The service icon is a generic placeholder. Upstream code is Apache-2.0; the bundled zeromq component is MPL-2.0; GeoLite2 data is provided by MaxMind under CC BY-SA 4.0.

## FAQ

**The password is rejected.**
Use username `admin` and the password shown in `AdminPassword` under Outputs. The default `admin/admin` has been rotated and no longer works.

**Links in status pages or notifications are wrong.**
The `PublicUrl` parameter generates absolute links. Leaving it empty does not break any feature; you can later edit `PUBLIC_URL` in `/opt/tianji/.env` and restart the containers.

**How do I let my team register?**
Registration is off and the endpoint is not callable. To enable it, set `ALLOW_REGISTER` to `true` in `/opt/tianji/.env` and run `docker compose up -d`.

**Why does the first deployment take a while?**
The first start runs Prisma database migrations. Later restarts are much faster. The template already includes readiness and health checks.

## Links

- Upstream repository: https://github.com/msgbyte/tianji
- Upstream documentation: https://tianji.msgbyte.com/
- License: Apache-2.0 (bundled zeromq under MPL-2.0; GeoLite2 data under CC BY-SA 4.0)
