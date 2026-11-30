# Platform Operations Tutorials on qlik.dev

Implementations of the Platform Operations tutorials on [qlik.dev](https://qlik.dev/manage/platform-operations/overview) are available in several tools.

## Authentication for tenant provisioning

Use an [organization-level OAuth client](https://qlik.dev/authenticate/oauth/create/create-organization-level-oauth-client/).
Choose a source tenant on the subscription where you want to create the new
tenant. That subscription must allow multiple tenants and have an available
tenant slot.

The examples use the source tenant's token to retrieve the signed `licenseKey`
from `/api/v1/licenses/overview`. They use a separate token issued by the
destination region's registration host to create the tenant. To access the new
tenant, they request a token from that tenant.

The current coverage of each tutorial is shown below:

| Example/ Docs covered      | [Create a tenant](https://qlik.dev/manage/platform-operations/create-a-tenant) | [Configure a tenant](https://qlik.dev/manage/platform-operations/configure-a-tenant) | [Add interactive user](https://qlik.dev/manage/platform-operations/add-an-interactive-user-to-a-tenant) | [Add themes & extensions](https://qlik.dev/manage/platform-operations/add-custom-themes-and-extensions) | [Deploy Qlik Sense app](https://qlik.dev/manage/platform-operations/deploy-content-to-a-tenant) | [Deploy automation](https://qlik.dev/manage/platform-operations/deploy-automation-to-a-tenant) |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |----------- |
| [Qlik Platform SDK (Python)](./sdk-python) | ✔ | ✔ | ✔ |  | ✔ |  |
| [Qlik Platform SDK (Typescript)](./sdk-typescript) | ✔ | ✔ | ✔ |  | ✔ |  |
| [Qlik CLI (bash)](./cli-bash) | ✔ | ✔ | ✔ |  | ✔ |  |
| [curl (bash)](./curl-bash) | ✔ | ✔ | ✔ |  | ✔ |  |
| [API Collection (Postman)](./api-collection) | ✔ | ✔ | ✔ |  | ✔ | ✔ |
