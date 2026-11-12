# ShopSphere frontend

The frontend is the React shop UI. The production image is nginx serving the built files on port 80.

## Where it sits

```mermaid
flowchart LR
  browser[Browser] --> shop[shop.env.infralabx.space]
  shop --> cf[CloudFront]
  cf --> alb[ALB]
  alb --> gw[api-gateway]
  gw --> apis[product user cart order payment]
```

The public shop name is served through CloudFront and the ALB. The Ingress target is `api-gateway`. This chart still runs the UI as its own Service so Argo CD can roll the image on its own. API calls from the UI use the `/api/...` paths on the shop host. Those paths are the gateway routes, not direct calls to the service pods.

Images on a product are URLs. A URL under `/images/` is fetched from CloudFront, which reads the private S3 bucket.

## How this service is released

The service repository holds the code, the Dockerfile, and the Helm chart. GitHub Actions is CI only.

1. A pull request runs secret scanning, tests, Helm lint, and an image build. Trivy scans that image. The image is not pushed.
2. A merge to `main` builds again, scans again, and pushes one tag to the dev ECR repository `dev-shopsphere-frontend`.
3. The same workflow updates only `frontend/values/dev.yaml` in [shopsphere-gitops](https://github.com/Johnson9393/shopsphere-gitops). The write uses a short-lived GitHub App token.
4. Argo CD in the dev cluster sees the new tag and syncs. QA, UAT, pre-prod, and prod do not change until a pull request in the GitOps repository copies that tag into the value file for that environment.
5. `@Johnson9393/qa-team` owns the QA and UAT value files. `@Johnson9393/release-team` owns pre-prod and prod. Prod does not sync itself. A person presses Sync in Argo CD.

The chart runs at least two replicas, spreads them across Availability Zones, keeps one pod available during a voluntary disruption, and scales up to six replicas when CPU stays above 70 percent.

Dev, QA, and UAT pull from the non-prod account registry. Pre-prod and prod value files name the registry in the prod account. The platform repository is [shopsphere-infra](https://github.com/Johnson9393/shopsphere-infra).
