# orders-worker

**worker** component of application **orders** (retail).

Customer order intake + fulfilment. Cloud-native flagship.

- **Application:** orders
- **Component role:** worker
- **Owner:** retail-platform@demo.co
- **Environments:** prod, staging
- **Runtime:** go (containers)
- **App depends on:** identity, payments, notifications, Stripe

## Build

No IaC in this repo. Built by the shared `orders-ci` Drone pipeline.
