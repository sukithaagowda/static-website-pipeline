# Static Website CI/CD Pipeline on AWS (CloudFront + WAF)

A static website that is built and deployed automatically on every push to main, served globally through Amazon CloudFront, protected by AWS WAF, and published on a custom domain with HTTPS.

*Live site:* https://www.sukithacicd.online (may be offline after the project was cleaned up to avoid AWS costs)

## Architecture

```
Developer -> GitHub -> CodePipeline -> CodeBuild -> S3 -> CloudFront -> AWS WAF -> End user
```

| Stage | Service | What it does |
|---|---|---|
| Source | GitHub (via AWS Connector for GitHub app) | Pipeline starts on every push to `main` |
| Build | AWS CodeBuild | Runs `buildspec.yml`, copies site files into `dist/` |
| Deploy | Amazon S3 | Stores the built files in a private bucket |
| Delivery | Amazon CloudFront | CDN with HTTPS; reads S3 through Origin Access Control (OAC) |
| Protection | AWS WAF | Blocks common attacks, bad IPs and request floods |
| DNS | Route 53 | Public and private hosted zones; `www` CNAME points to CloudFront |
| TLS | AWS Certificate Manager | Public certificate (us-east-1) for the custom domain |

## Repository contents

| File | Purpose |
|---|---|
| `index.html`, `style.css` | The website |
| `package.json` | `build` script: `mkdir -p dist && cp index.html style.css dist/` |
| `buildspec.yml` | CodeBuild instructions (Node.js 20, `npm install`, `npm run build`, publish `dist/`) |

## How it works

1. I push a change to `main`.
2. CodePipeline detects the push and starts a run.
3. CodeBuild installs dependencies, runs the build and outputs the `dist/` folder as an artifact.
4. The Deploy stage extracts the artifact into the S3 bucket.
5. CloudFront serves the files over HTTPS on `www.sukithacicd.online`, with AWS WAF inspecting each request.

## Security

- **Private S3 bucket**: Block Public Access is on; only CloudFront can read it through OAC.
- **AWS WAF
