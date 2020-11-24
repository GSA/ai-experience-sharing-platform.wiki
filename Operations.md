## Deployment

This document provides explanation of
the AIP agile development process
and the production deployment process.

---

AIP could be deployed in at least 3 environments.

1. [Staging](https://aip-staging.app.cloud.gov) - updated multiple times daily. used for continually integrating in-development code
1. [Demo](https://aip-demo.app.cloud.gov) - a stable, longer-lived environment for AIP gov customers to test in. Demo may be used to preview a pre-release version of AIP.
1. [Production](https://ai.gsa.gov) - the live site

These environments are managed via [cloud.gov](https://cloud.gov),
and are currently configured to run on Cloud Foundry, but can run elsewhere with relatively little modification.

Each Developer is expected to
be able to develop AIP on their own cloud.gov instance as well.

### How to Deploy AIP

Deploying AIP requires pushing a directory of code (the AIP repo or CI build output) to an application instance in cloud.gov's Cloud Foundry using the `deployment/manage.sh deploy -o <cloud.gov organization name> -s <cloud.gov space name>` command. Before deploying
the React UI needs to be built and copied to the headless CMS Strapi using `pushd ui && npm run build && cp -R build ../cms/public/ && popd`. The Strapi admin ui needs to be built next with `pushd cms && npm run build && popd`. The react frontend may 
need environment variables set depending on the environment. Those variables are listed at https://github.com/GSA/ai-experience-sharing-platform/blob/main/.github/workflows/main.yml#LC66:~:text=REACT_APP_API_URL

This can be done 1) manually via command line or 2) in an automated way, using a [continuous integration](https://en.wikipedia.org/wiki/Continuous_integration) tool like Github Actions. Automated 
deployment is *strongly* encouraged, manual deployment should be a last resort or escape hatch.

The github action deployment step is documented at https://github.com/GSA/ai-experience-sharing-platform/blob/main/.github/workflows/main.yml#LC122:~:text=deploy%3A
The github action frontend build step is documented at https://github.com/GSA/ai-experience-sharing-platform/blob/main/.github/workflows/main.yml#LC28:~:text=build_frontend%3A
The github action backend build step is documented at https://github.com/GSA/ai-experience-sharing-platform/blob/main/.github/workflows/main.yml#LC76:~:text=build_backend%3A

###### Using Terraform

`terraform deploy deployment/workspaces/name_here` requires a workspace to be configured and referenced.
To bootstrap the nessessary cloud foundry services needed for terraform use `./deployment/manage.sh setup -o <cloud.gov organization name> -s <cloud.gov space name>`

## AIP Development Process

Software Product teams develop conventions related to
the development process. The steps below represent the flow of code from a developer's machine through multiple gates, to production.

##### How git branches are used

* Code that is releasable lives in the `main` branch on GitHub.
* Code that is stable lives in the `main` branch.
* Code that is in-development lives in the `develop` branch.
* Developers work in feature-branches, created off the `develop` branch.

##### How code flows from feature to develop to master to production

* LOCAL DEVELOPMENT
* Feature branches are pushed to https://aip-dev-name-of-dev.app.cloud.gov (each Dev has their own Dev environment)
* Feature branches are submitted as Pull Requests and reviewed in GitHub
* All commits are pushed here, to this AIP code repository
 * Upon code commit, Github Actions runs automated tests
 * upon code commit, CodeQL runs automated code scans
* When a feature branch is code reviewed and clicked-through on , it may be merged to `develop`
* When a story is completed and ready for Acceptance, a Developer pushes the `develop` or `feature/feature_name` branch to the Staging environment
  * [ ] green (passing) master builds get deployed to [Staging](https://aip-staging.app.cloud.gov) automatically via CircleCI
* ON STAGING...
* Product Owner accepts or rejects stories and/or features on the [Staging](https://aip-staging.app.cloud.gov) environment.
* 👀 CODE REVIEW
* When stories in `develop` are Accepted by the Product Owner on Staging, they can be merged to `main` with the Team's discretion
* the `develop` branch is merged to `main` via Pull Request
  * [ ] green (passing) master builds get deployed to [Demo](https://aip-demo.app.cloud.gov) automatically via Github Actions
* ON DEMO...
* Users can use the product and share feedback continuously in a Demo environment
* CREATING A RELEASE:
* releases are tagged using semantic versioning. for example: `git tag 0.0.1`
* 🚢 TO PRODUCTION!
  * [ ] green (passing) master builds can be merged to `main` and then deployed to [Production](https://ai.gsa.gov) by coordinating with TODO

### Environment variables

AIP requires multiple environment variables to be setup for each application instance. https://www.npmjs.com/package/dotenv can ease the configuration and management of environment variables. Variables 
can be discovered by searching for the function `env()`. https://github.com/GSA/ai-experience-sharing-platform/search?q=env

Configuration values are to be set in the cloud.gov application instance as environment variables.

There is an audit trail for changing cloud.gov environment variables via the Cloud Foundry API. https://apidocs.cloudfoundry.org/253/events/list_user_provided_service_instance_update_events.html

| name                 | description                                                                                                  | required | default   |   |
|----------------------|--------------------------------------------------------------------------------------------------------------|----------|-----------|---|
| S3_ACCESS_KEY_ID     | IAM Account Key used for Simple email service                                                                | no       |           |   |
| S3_SECRET_ACCESS_KEY | IAM Account Access Key used for Simple email service                                                         | no       |           |   |
| S3_REGION            | specifies AWS region                                                                                         | no       | us-east-1 |   |
| NEW_RELIC_KEY TODO   | API Key for New Relic. The New Relic Key is the same for Staging and Production.                             | no       |           |   |
| CF_FAKE              | Setting this to 1 enables AIP to grab the environment variables here as cloud foundry user provided services | no       |           |   |
| DATABASE_NAME        | Database name to connect to                                                                                  | no       |           |   |
| DATABASE_USERNAME    | Database username to use                                                                                     |          |           |   |
| DATABASE_PASSWORD    | Database password to use                                                                                     |          |           | n |
| DATABASE_PORT        | Database port to use                                                                                         |          |           |   |

---

## Additional Notes for Developers

If you do not set any environment variables AIP will create and use a local sqlite db. The same local connection type is made with 
sqlite for unit tests but with a different sqlite file.

#### General Developer Prerequisites

An onboarding AIP Developer should have access to the following tools.

* GSA Email
* cloud.gov
* GitHub

### Configuring s3

AIP uses s3 buckets, which are provided as Cloud.gov service.

AIP stores media content

Here's how to configure cloud.gov S3 for AIP:

https://github.com/GSA/ai-experience-sharing-platform/blob/main/deployment/modules/space/main.tf#LC27:~:text=%22strapi%2Dimage%2Dbucket%22,-%7B

### Configuring Github Actions to deploy to cloud.gov

Setup the space with `deployment/manage.sh setup -o <cloud.gov organization name> -s <cloud.gov space name>`
View the cloud.gov Service Accounts with `deployment/manage.sh show -o <cloud.gov organization name> -s <cloud.gov space name>`
Quickly use the accounts with `source deployment/manage.sh export -o <cloud.gov organization name> -s <cloud.gov space name>`

Use the 
in CircleCI to push successful builds to environments
automatically (continuous deployment),
or with a click of a button (when 🚢 shipping software is a business decision).

---

# Deployer Accounts

AIP uses Cloud.gov Service Accounts are used to deploy the application from Github Actions

### for Staging and Demo environments

Setup the space with `deployment/manage.sh setup -o <cloud.gov organization name> -s <cloud.gov space name>`

### for Production environment

Setup the space with `deployment/manage.sh setup -o <cloud.gov organization name> -s <cloud.gov space name>`

---

###### References:

* https://cloud.gov
* https://docs.cloudfoundry.org
* https://www.terraform.io/docs/cli-index.html
* https://registry.terraform.io/providers/cloudfoundry-community/cloudfoundry/latest/docs
* https://docs.github.com/en/free-pro-team@latest/actions
* https://github.com/GSA/ai-experience-sharing-platform/security/code-scanning
* https://github.com/GSA/ai-experience-sharing-platform/network/alerts
