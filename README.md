<p align="center">
  <a href="https://hetshah-188.vercel.app/"><img src="./skyline.svg" width="100%" alt="Het Shah — Cloud &amp; DevOps · Visit my portfolio"></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/hetshah188"><img src="./linkedin.svg" height="36" alt="Connect on LinkedIn"></a>&nbsp;
  <a href="https://hetshah-188.vercel.app/"><img src="./portfolio.svg" height="36" alt="Visit my portfolio"></a>
</p>

I’m a Computer Engineering student in Ahmedabad and an **AWS Certified Cloud Practitioner**. I like turning manual deployments into a single `git push`.

[Explore my projects](#featured-projects) &nbsp;·&nbsp; [Try a DevOps challenge](#debug-a-deployment) &nbsp;·&nbsp; [Browse all repositories ↗](https://github.com/hetshah-188?tab=repositories)

## Featured projects

### [AWS infrastructure with Terraform](https://github.com/hetshah-188/aws-terraform-devops-assessment)

I used Terraform to set up a VPC across two Availability Zones, with an Application Load Balancer in front of an EC2 Auto Scaling group.

<details>
<summary><strong>Follow a request from the browser to EC2</strong></summary>

1. The browser connects over HTTPS. The load balancer presents a certificate from AWS Certificate Manager.
2. A listener rule selects a target group. The load balancer forwards the request to a healthy EC2 instance in that group.
3. The instance serves the page. The load balancer sends the response back to the browser.

For this project, I added a CNAME record to validate my subdomain and checked the certificate status with the AWS CLI.

</details>

### [Portfolio deployment with GitHub Actions](https://github.com/hetshah-188/portfolio)

I automated deployment of a static version of my portfolio to Amazon S3. A push to GitHub starts the workflow.

<details>
<summary><strong>See what happens after a push</strong></summary>

1. GitHub Actions checks out the latest files.
2. The workflow authenticates to AWS using credentials stored in GitHub Actions secrets.
3. It syncs the site files to S3. I can check the deployment logs in the [Actions tab](https://github.com/hetshah-188/portfolio/actions).

[Visit my portfolio ↗](https://hetshah-188.vercel.app/)

</details>

### [Life4U · Blood bank management](https://github.com/hetshah-188/Life4U)

I built a blood bank management system that tracks donors, blood requests, and available blood units.

<details>
<summary><strong>Look inside the API</strong></summary>

I used Node.js and Express for the API, JWTs for authentication, and Sequelize to read and write PostgreSQL records.

</details>

## Debug a deployment

The home page works, but the load balancer marks the instance unhealthy. It expects `200` from `/health`. You find these two lines in the server log.

```text
GET /          200 OK
GET /health    404 Not Found
```

**What would you change first?** Open an answer to check your reasoning.

<details>
<summary><strong>A</strong> · Add another EC2 instance</summary>

A second instance running the same app would return the same `404`. Adding capacity won’t fix a missing route.

</details>

<details>
<summary><strong>B</strong> · Check the health endpoint</summary>

**That’s it.** The server answered, but the route was missing. I’d implement `/health` or point the check at an existing readiness endpoint. Then I’d verify that it returns `200` when the app is ready and that the target becomes healthy.

[How AWS checks target health ↗](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)

</details>

<details>
<summary><strong>C</strong> · Increase the timeout</summary>

The server already responded with `404`. Giving it more time won’t change the response code.

</details>

---

If you’re working on cloud infrastructure or hiring for a junior DevOps role, [let’s connect on LinkedIn](https://www.linkedin.com/in/hetshah188).
