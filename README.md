# Eurus

## Generalities

Eurus will be a collection of production-ready multi-tenant platforms,
geared mostly towards small and medium-sized businesses.
Enterprise-size business might want to use it, but in my experience it
will require a lot of work to fit the compliance and governance
requirements of such businesses.

It is declined into three versions:
  1. [eurus-aws](eurus-aws): A multi-tenant platform built using only
     AWS managed services.
  2. [eurus-eks](eurus-eks): A multi-tenant platform that leverages
     Kubernetes for its workloads (using EKS) and AWS managed services
     for almost everything else.
  3. [eurus-k8s](eurus-k8s): A multi-tenant platform running purely on
     Kubernetes (although some cloud-specific addition will be
     required).

Please check the top-level README file of each repo for more details
and instructions on how to use.

## Specifications

Each reference platform will have the following capabilities:
  - Management of multiple environments, eg: dev, staging, prod
  - Management of multiple tenants, including easy onboarding and
    segregation between tenants
  - Single YAML configuration file describing all the platform
    components' parameters for a given environment, except for
    secrets. Secrets will be stored in the secret store of choice for
    the given solution, and the single configuration files holds
    references to those secrets.
  - Single YAML configuration file per tenant describing all the
    configuration parameters for this tenant. Again, it will just
    reference secrets that will be stored elsewhere.
  - CI/CD done using GitHub Actions
  - CI/CD has smoke tests for infrastructure components
  - CI/CD has unit tests for tenant apps
  - CI/CD has promotion mechanisms for infrastructure components
  - CI/CD has promotion mechanisms for tenant apps
  - CI/CD has DevSecOps features
  - CI/CD with zero downtime deployment for tenant workloads
  - CI/CD pipelines must be very fast
  - Engineers should be able to run the commands executed by the CI/CD
    pipelines locally on their computers as far as possible
  - Infrastructure-as-code using OpenTofu, and Terragrunt when
    relevant; no manual steps
  - OpenTofu states to be stored in S3, with DynamoDB for locking
  - Run containerised stateless workloads
  - Databases (MySQL, Postgres, MongoDB, Redis, etc.)
  - Object-based storage
  - Ingress: securely accept incoming traffic from both the internet
    and internal traffic. There will be one ingress per tenant.
  - Egress: securely allow outgoing traffic to on-prem services (and
    others). There will be one egress per tenant.
  - Observability:
      * Logging
      * Metrics
      * Distributed tracing
      * Alerting
  - High availability for every component
  - Autoscaling for every component
  - High security
  - Disaster recovery with 1h RPO and 4h RTO
  - Principle of least privilege applied at all levels
  - Ability to allocate costs to tenants according to their
    consumption of the platform features
  - Built-in secret management capabilities including automated secret
    rotation
  - The various features are continuously monitored to ensure their
    proper operations and alerts are generated whenever a feature has
    a failure
  - Ability for one tenant to query the API of another tenant in a
    controlled way
  - Ability to simulate errors in the platform
  - Ensure everything is robust and simple. Avoid fragility due to
    complexity.

Nice to have:
  - Run containerised stateful workloads (this is a nice to have
    because in my experience, this is rarely required in actual
    projects).

Reference application: https://github.com/GoogleCloudPlatform/microservices-demo/

Out of scope:
  - Creation and management of AWS accounts
  - Compliance
  - Governance
  - Self-hosted GitHub runners
  - User and permissions management for platform engineers, tenants
    and end users
  - Configuration, permissions and branch protections in GitHub
  - Cross-region setups on AWS

Mini-ADRs:
  - I decided to use GitHub rather than GitLab. Most of the
    enterprise-level companies I worked for use GitLab, but smaller
    copmanies typically use GitHub, and Eurus is designed mostly for
    such companies. If a large company wants to use Eurus, they will
    most likely need to modify it extensively anyway.
  - Engineers should be able to run the commands that are run by the
    CI/CD pipeline. This is very important to shorten the debug cycle.
    Long-running pipelines are, in my experience, the #1 drag on
    engineers' productivity. So being able to run as much as possible
    locally (as long as it's not for a production workload) will
    vastly improve their experience. At a minimum, they should be able
    to run some pre-flight checks to increase the chances of the
    pipeline succeeding.
  - The disaster recovery RPO and RTO are chosen to be reasonable for
    the target audience.
  - IaC will be done using OpenTofu because it is the de-facto
    standard today. Wrappers such as Pulumi or Spacelift are avoided
    because (1) they might cause issues with governances and
    compliance, and (2) they are usually prescriptive and limiting.
  - The environments will be organised in one repository, one
    environment per folder. An alternative is to use one branch per
    environment, and although I like this approach, the folder
    approach is easier to reason with and work with, so more suitable
    for the audience of this project.
  - Usually, I am not in favour of mono-repos. However, in order to
    facilitate cloning the code for these platforms, the number of
    repositories will be kept low, if possible one mono-repo per
    platform.

## Miscellaneous

Scenarios where a DR solution can help but not an HA solution:
  - Ransomware
  - Cyberattack/Insider threat
  - Human error (eg: delete DB, misconfiguration)
  - Massive cloud provider outage (eg: an entire AWS region goes down)
  - Company found non-compliant and is forced to shutdown the entire
    operation, and has to create a new compliant setup

Example list of tags/labels:
  - A descriptive name for the resource
  - Name of Terragrunt unit, Helm chart or ArgoCD app that deployed
    this resource
  - File and line in source code
  - Date and time the resource has been deployed for the first time
  - Date and time the resource was last updated
