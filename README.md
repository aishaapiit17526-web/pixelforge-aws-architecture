# PixelForge AWS Architecture and Migration Plan

A design for moving a fictional game company, PixelForge Interactive, from its own servers to AWS. I made it for a university assignment at APIIT Sri Lanka.

This is a design and a plan. It was not built in AWS.

![Proposed AWS architecture](architecture.png)

## Before: the current setup

![Current PixelForge infrastructure](current-infrastructure.png)

PixelForge has players in Europe and Asia. Its servers have a fixed capacity, so launches and weekends slow the games down. Its backup and recovery targets are unknown, and it is worried about DDoS attacks, ransomware and stolen accounts.

## Security in the design

| Risk | Control |
| --- | --- |
| DDoS and web attacks | AWS WAF and Shield in front of both regions |
| Stolen player accounts | Amazon Cognito sign-in with MFA |
| Staff with too much access | IAM with least privilege |
| Servers exposed to the internet | EC2 and RDS in private subnets |
| Private data crossing the internet | VPC endpoints for S3 and DynamoDB |
| Threats going unnoticed | GuardDuty, CloudWatch and CloudTrail |
| Data loss | AWS Backup, and a database copy in a second region |

## Main design choices

- **Two regions:** London is the main region. Singapore serves players in Asia and is used for disaster recovery.
- **Two Availability Zones in each region:** the RDS standby does not serve requests. It takes over if the primary fails.
- **GameLift for live games:** players need a steady connection with low delay, so these sessions do not go through the load balancer.
- **Lambda for short tasks:** checking purchases, saving match results and processing uploads.

<details>
<summary>Detailed version with AWS icons</summary>

This view from the assignment shows more of the services. The diagram at the top is the corrected one, so follow that one where the two differ, such as how the databases connect.

![Detailed AWS topology](detailed-topology.png)

</details>

## Migration plan

1. **Assess:** list the servers, databases and how they depend on each other.
2. **Pilot:** set up the network, IAM, monitoring and backup first.
3. **Move:** transfer the databases, applications and game servers in stages, with a way to roll back.
4. **Improve:** adjust capacity using real player data.

The old and new systems run together until the data matches. The final switch avoids launches and weekends.

## Limits

- WAF cannot stop cheating on the player's own device, so the server must check important actions.
- Recovery targets, PCI DSS scope and the current failover setup still need to be confirmed with the company.
