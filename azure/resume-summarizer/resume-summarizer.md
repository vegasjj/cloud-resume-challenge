# Resume Summarizer Implementation

I integrated a **Resume Summarizer** feature into the existing **Cloud Resume** application for users to receive AI generated summaries that would allow them to determine if their resume stands out key qualifications to recruiters.

## Flowchart

```mermaid
flowchart TB
    A["Browser<br/>(resume page)"] -->|"POST /resume-summarizer/summarize<br/>subscription key in header"| B["Azure API Management<br/>(Consumption SKU)"]
    B -->|"Rate limit<br/>Payload validation<br/>CORS<br/>Method restriction<br/>Quota enforcement"| B
    B -->|"POST /api/summarize<br/>+ function key"| C["Azure Function<br/>(auth_level=FUNCTION)"]
    C -->|"Private Endpoint<br/>(VNet integrated)"| D["Azure OpenAI<br/>deployment"]

    D -->|"Summary response"| C
    C -->|"JSON response"| B
    B -->|"JSON response"| A

    subgraph VNet["VNet"]
        direction TB
        E["Azure Function<br/>delegated subnet"] --- F["Azure OpenAI<br/>private endpoint subnet"]
    end

    C -.->|"VNet Integration"| E
    F -.->|"Private Link"| D
```

1. The **Resume Summarizer** takes the user's resume text as input.
2. A POST request is made to an **Azure API Management** instance (**Azure APIM**), to provide ingress protection using rate limiting, payload size validation, CORS, HTTP methods restrictions and usage quotas.
3. If the user's request pass all validations at the gateway level, the resume text is sent to be handled by a **serverless Python API** supported by an **Azure Function**.
4. The API makes secure calls to a deployed model (OpenAI GPT-4.1 Nano in this case) to process the resume text and return a concise summary to be displayed for the user.

## Key Design Decisions

- **Azure APIM** was chosen as external gateway for this architecture because of its ability to scale to zero (consumption SKU) saving costs while in idle state. In a production environments with a predictable enterprise budget to justify a fixed monthly fee, another choice could be **Azure Application Gateway** or **Azure Front Door** as this services offer native features to prevent bot abuse, WAF rate limiting rules, among others.
- The *APIM subscription key* is hardcoded into the client side JavaScript logic (when the [deployment pipeline](#deployment-pipeline) is executed) so POST requests can access the gateway. This is an acceptable risk as detailed in [security considerations](#L53) below.
- The `/summarize` API was added as a [new function](#python-api) to the [existing function app](#5-modify-existing-function-app) used to host the `/visitor_counter` API (both functions share the same structure, error handling schema and authentication flow to communicate with backend resources).
- To maintain compatibility and consistency, the `/summarize` API was coded in **Python**.
- The **Responses API** was chosen over the **Chat completions API** to call the OpenAI model for its simplified syntax and future-proof support as the most modern OpenAI API.
- An [`Azure OpenAI` resource](#2-azure-openai-account--model-deployment) was chosen because this project will not need models outside the OpenAI catalog. However, if requirements change in the future to include third party models, it will be necessary to change it to a `Foundry` resource.
- `GPT-4.1-nano` was chosen as the OpenAI model because of its cost-effectiveness, as resume summarization doesn't have a need for more capable or expensive models.

## Key security Considerations

- To prevent malicious traffic to reach the `/summarize` API (or the OpenAI model), each request if forced to go through a series validations at the gateway level:
  - **HTTP methods restrictions**: only POST requests are allowed to pass.
  - **CORS**: only incoming requests from `https://resume.technicalmind.cloud` are allowed to pass.
  - **Rate limiting**: only 5 requests per minute are allowed (this restriction is share among all users [due to limitations of the APIM consumption SKU](#L49))
  - **Quota**: only 100 requests per day are allowed (this restriction is share among all users [due to limitations of the APIM consumption SKU](#L49)). Quota restrictions must be apply at [product level](#12-product--subscription) not at API level.
  - **Payload size**: the maximum payload size allowed cannot exceed 65,536 bytes, which accounts for a maximum of 10,000 characters of resume text (enforced client side) + non-ASCII text + JSON overhead.
- Unfortunately, both `rate-limit-by-key` and `quota-by-key` are not possible in the *Azure APIM consumption tier* (which would allow for *rate limit* and *quota* to be measure by individual IP addresses) so subscription based limiting is the next best thing (shared `rate-limit` and `quota` allowance for all users). As a consequence, *is not possible to separate malicious traffic from legitimate traffic*, so a potential attacker could cause service interruptions for all visitors. *This risk is acceptable in this demo project*, but cannot be recommended in production environments where legitimate traffic must be protected while *malicious traffic is blocked/throttled*.
- The `/summarize` API is supported by an *Azure Function App with an authenticated function* (preventing anonymous requests to bypass the *Azure APIM instance*).
- The `/summarize` API can only make calls to the **Azure OpenAI deployment** through the function app's *system-assigned managed identity* as local authentication is disable for the **Azure OpenAI** resource (API keys cannot be used).
- The **Azure Open AI resource** is accessible by *private endpoint only* (the function app is VNet-integrated so it can reach the model through the private link).
- The risk of publishing the *Azure APIM subscription key* in client side JavaScript is acceptable in this case as it only provides [throttling functionality](#L49). The OpenAI deployment is behind three layers (an authenticated function, a private endpoint and RBAC permissions set through a managed identity) which provide the real security boundary.
- To avoid potential secret leaking in requests made outside the application (e.g. `curl`) the *Azure APIM subscription* must still be set with `allow_tracing=false`. This way, malicious users cannot access sensitive information, like the function app key, to bypass the gateway using the subscription key.
- Outbound data loss prevention doesn't need to be setup for this implementation *as only basic inference for summarization is performed*, which is then returned to the application directly. *No tool calls or model-initiated access to external access is supported* as the current pipeline is one way (from the application to the model deployment). Also, data is processed within an **Enterprise Date Boundary** meaning:
  - Resumes submitted will never be used to train models.
  - Summaries will be processed statelessly in memory (subject to transient abuse logs).

## Changes to the current project

The implementation touches four layers: [Backend infrastructure](#backend-infrastructure), [Python API code](#python-api), [Frontend HTML/CSS/JS](#frontend--html-css-javascript), and [Deployment pipeline](#deployment-pipeline).

### Backend Infrastructure

All new resources are added to [main.tf](../backend-resources/main.tf#L356), [variables.tf](../backend-resources/variables.tf#L79), and [outputs.tf](../backend-resources/outputs.tf) following the existing **Terraform** flat resource structure.

#### [MODIFY] `variables.tf`

New variables were added to support **Azure OpenAI**, networking resources and **Azure APIM**

```hcl
variable "openai_account_name" {
  description = "Name of the Azure OpenAI account."
  default     = "oai-crc-prod-001"
  type        = string
}

variable "openai_model_name" {
  description = "Name of the Azure OpenAI model deployment."
  default     = "gpt-41-nano"
  type        = string
}

variable "openai_sku" {
  description = "SKU for the Azure OpenAI account."
  default     = "S0"
  type        = string
}

variable "vnet_name" {
  description = "Name of the Virtual Network."
  default     = "vnet-crc-prod-001"
  type        = string
}

variable "subnet_function_name" {
  description = "Name of the subnet delegated to the Function App."
  default     = "snet-func-crc-prod"
  type        = string
}

variable "subnet_pe_name" {
  description = "Name of the subnet for private endpoints."
  default     = "snet-pe-crc-prod"
  type        = string
}

variable "apim_name" {
  description = "Name of the Azure API Management instance."
  default     = "apim-crc-prod-001"
  type        = string
}

variable "apim_publisher_name" {
  description = "Publisher name for APIM."
  default     = "Cloud Resume Challenge"
  type        = string
}

variable "apim_publisher_email" {
  description = "Publisher email for APIM."
  default     = "vegasjj@gmail.com"
  type        = string
}
```

#### [MODIFY] `main.tf`

The following resource blocks were **appended** to `main.tf`. The existing function app resource (which also supports the `/visitor_counter` API) was also **modified** to add VNet integration and OpenAI environment variables (as stated in [design decisions](#L35)).

##### 1. Virtual Networks & Subnets

- A virtual network was added with two subnets associated with it.
- One subnet was [delegated to the function app](#5-modify-existing-function-app) to enable *virtual network integration* (delegated subnets cannot have other resources attached to them).
- The second subnet is tasked with supporting the [private endpoint for the **Azure OpenAI**](#3-private-endpoint--dns) resource.

```hcl
resource "azurerm_virtual_network" "vnet" {
  name                = var.vnet_name
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  address_space       = ["10.0.0.0/16"]
}

resource "azurerm_subnet" "snet_func" {
  name                 = var.subnet_function_name
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.0.1.0/24"]

  delegation {
    name = "func-delegation"
    service_delegation {
      name = "Microsoft.App/environments"
      actions = [
        "Microsoft.Network/virtualNetworks/subnets/action"
      ]
    }
  }
}

resource "azurerm_subnet" "snet_pe" {
  name                 = var.subnet_pe_name
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.0.2.0/24"]
}
```

##### 2. Azure OpenAI Account & Model Deployment

- An **Azure OpenAI** resource is added to support OpenAI models deployments (no third party models are needed for the project).
- Public access is disabled (only accessible through private endpoints).
- Local authentication is disabled (Entra ID authentication/authorization is the only way to access the resource and model deployments).
- An on-demand deployment is associated with the **Azure OpenAI** resource using the `gpt-4.1-nano` model.

```hcl
resource "azurerm_cognitive_account" "openai" {
  name                          = var.openai_account_name
  location                      = azurerm_resource_group.rg.location
  resource_group_name           = azurerm_resource_group.rg.name
  kind                          = "OpenAI"
  sku_name                      = var.openai_sku
  public_network_access_enabled = false
  local_auth_enabled            = false
  custom_subdomain_name         = var.openai_account_name
}

resource "azurerm_cognitive_deployment" "gpt41nano" {
  name                 = var.openai_model_name
  cognitive_account_id = azurerm_cognitive_account.openai.id

  model {
    format  = "OpenAI"
    name    = "gpt-4.1-nano"
    version = "2025-04-14"
  }

  sku {
    name     = "GlobalStandard"
    capacity = 10
  }
}
```

##### 3. Private Endpoint & DNS

- A private endpoint is associated with the **Azure OpenAI** resource and a [subnet specifically created for this purpose](#1-virtual-networks--subnets).
- The `time_sleep` resource is needed for **Terraform** to wait until the **Azure OpenAI** resource is fully deployed, otherwise it attempts to create it too soon and throws an error.
- A private DNS zone for the namespace `privatelink.openai.azure.com` is associated with the private endpoint.
- The private DNS zone is linked to the [virtual network containing both the vnet-integrated function app and the **Azure OpenAI** resource](#1-virtual-networks--subnets) so the private endpoint can be resolved properly.

```hcl
resource "time_sleep" "wait_for_cognitive_account" {
  depends_on = [azurerm_cognitive_account.openai]

  create_duration = "30s"
}

resource "azurerm_private_endpoint" "openai_pe" {
  name                = "pe-oai-crc-prod-001"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  subnet_id           = azurerm_subnet.snet_pe.id

  private_service_connection {
    name                           = "psc-oai-crc-prod-001"
    private_connection_resource_id = azurerm_cognitive_account.openai.id
    subresource_names              = ["account"]
    is_manual_connection           = false
  }

  private_dns_zone_group {
    name                 = "openai-dns-zone-group"
    private_dns_zone_ids = [azurerm_private_dns_zone.openai_dns.id]
  }

  depends_on = [
    time_sleep.wait_for_cognitive_account
  ]
}

resource "azurerm_private_dns_zone" "openai_dns" {
  name                = "privatelink.openai.azure.com"
  resource_group_name = azurerm_resource_group.rg.name
}

resource "azurerm_private_dns_zone_virtual_network_link" "openai_dns_link" {
  name = "openai-dns-vnet-link"
  private_dns_zone_id = azurerm_private_dns_zone.openai_dns.id
  virtual_network_id  = azurerm_virtual_network.vnet.id
}
```

##### 4. RBAC — Cognitive Services OpenAI User Role Assignment

- As the **Azure OpenAI** resource [doesn't allow local authentication](#2-azure-openai-account--model-deployment) (API keys are disabled), it is necessary to assign the `Cognitive Services OpenAI User` role to the function app's managed identity so the `/summarize` API can make inference calls to the model.
- [During deployment](#deployment-pipeline), the managed identity [associated with the workflow](../backend-resources/README.md#setting-up-authentication-for-automation-workflow) must have proper authorization (`Role Based Access Control Administrator`) as the `Contributor` role cannot set RBAC permissions.

```hcl
resource "azurerm_role_assignment" "func_openai_user" {
  scope                = azurerm_cognitive_account.openai.id
  role_definition_name = "Cognitive Services OpenAI User"
  principal_id         = azurerm_function_app_flex_consumption.func.identity.0.principal_id
}
```

##### 5. Modify Existing Function App

The existing function app resource was updated with two changes (Virtual Network integration and OpenAI environment variables):

```diff
 resource "azurerm_function_app_flex_consumption" "func" {
   name                                     = var.function_app_name
   resource_group_name                      = azurerm_resource_group.rg.name
   location                                 = azurerm_resource_group.rg.location
   service_plan_id                          = azurerm_service_plan.sp.id
   
   storage_container_type                   = "blobContainer"
   storage_container_endpoint               = "${azurerm_storage_account.st.primary_blob_endpoint}${azurerm_storage_container.sc.name}"
   storage_authentication_type              = "StorageAccountConnectionString"
   storage_access_key                       = azurerm_storage_account.st.primary_access_key
   runtime_name                             = "python"
   runtime_version                          = "3.12"
   webdeploy_publish_basic_authentication_enabled = false
   # TO-DO Need to dig into this
   client_certificate_mode                  = "Required"
   https_only                               = true
+  virtual_network_subnet_id                = azurerm_subnet.snet_func.id
   identity {
     type = "SystemAssigned"
   }
   
   site_config {
     application_insights_connection_string = azurerm_application_insights.ai.connection_string
     http2_enabled                          = true
     cors {
       allowed_origins = ["https://portal.azure.com", "https://resume.technicalmind.cloud"]
     }
   }
 
   app_settings = {
     COSMOS_DB_ACCOUNT_NAME  = var.cosmosdb_account_name
     COSMOS_DB_PARTITION_KEY = "counter_partitionkey"
     COSMOS_DB_ROW_KEY       = "counter_rowkey"
     COSMOS_DB_TABLE_NAME    = var.cosmosdb_table_name
+    AZURE_OPENAI_ENDPOINT   = azurerm_cognitive_account.openai.endpoint
+    AZURE_OPENAI_DEPLOYMENT = var.openai_model_name
   }
   # Dig into the need of this tag
   tags = { 
     "hidden-link: /app-insights-resource-id" = azurerm_application_insights.ai.id
    }
 }
```

##### 6. Retrieve Function App Host Keys

- A data source was needed to retrieve the functions app's default function key that was later configured in the **Azure APIM** instanced as [a secret name value](#8named-value--function-key-secret).

```hcl
data "azurerm_function_app_host_keys" "func_keys" {
  name                = azurerm_function_app_flex_consumption.func.name
  resource_group_name = azurerm_resource_group.rg.name
}
```

##### 7. API Management Instance (Consumption SKU)

- An **Azure APIM** instance using the consumption SKU was added.

```hcl
resource "azurerm_api_management" "apim" {
  name                = var.apim_name
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  publisher_name      = var.apim_publisher_name
  publisher_email     = var.apim_publisher_email
  sku_name            = "Consumption_0"
}
```

##### 8.Named Value — Function Key (Secret)

- Stored the [function app's default function key](#6-retrieve-function-app-host-keys) as a secret named value so it could be [referenced in policies without exposing the value in XML](#11-api-level-policy--all-protections).

```hcl
resource "azurerm_api_management_named_value" "func_key" {
  name                = "func-crc-default-key"
  resource_group_name = azurerm_resource_group.rg.name
  api_management_name = azurerm_api_management.apim.name
  display_name        = "func-crc-default-key"
  value               = data.azurerm_function_app_host_keys.func_keys.default_function_key
  secret              = true
}
```

##### 9.API Definition

- An **API definition** is associated with the **Azure APIM** instance to represent the `/summarize` API in the backend.
- A [subscription key is required](#12-product--subscription) to access this **API definition**

```hcl
resource "azurerm_api_management_api" "resume_api" {
  name                  = "resume-summarizer-api"
  resource_group_name   = azurerm_resource_group.rg.name
  api_management_name   = azurerm_api_management.apim.name
  revision              = "1"
  display_name          = "Resume Summarizer API"
  path                  = "resume-summarizer"
  protocols             = ["https"]
  subscription_required = true
  service_url           = "https://${azurerm_function_app_flex_consumption.func.default_hostname}/api"
}
```

##### 10. API Operation — POST /summarize

- A POST **API operation** is configured for the **API definition** so it cac be called using `/summarize` from the application (frontend).

```hcl
resource "azurerm_api_management_api_operation" "summarize" {
  operation_id        = "summarize-resume"
  api_name            = azurerm_api_management_api.resume_api.name
  api_management_name = azurerm_api_management.apim.name
  resource_group_name = azurerm_resource_group.rg.name
  display_name        = "Summarize Resume"
  method              = "POST"
  url_template        = "/summarize"
}
```

##### 11. API-Level Policy — All Protections

The policy is applied at the **API level** (not the POST operation level) to cover all operations including the implicit OPTIONS preflight needed to handle CORS (as an explicit OPTIONS operation is not defined).

The policy is written in a XML body and enforces the following validations to every request:

- **CORS** — Allows `https://resume.technicalmind.cloud` origin with POST method
- **HTTP method restriction** — Blocks all methods except POST and OPTIONS (preflight)
- **Payload size validation** — Rejects requests over 65,536 bytes (~10K chars + non-ASCII text + JSON overhead)
- **Rate limiting** — 5 calls per 60 seconds per subscription (appropriate for AI summarization — prevents abuse while allowing normal use)
- **Function key authentication** — Appends the function key as `x-functions-key` header to the backend request (the value is taken from the configured [secret name value](#8named-value--function-key-secret))

```hcl
resource "azurerm_api_management_api_policy" "resume_api_policy" {
  api_name            = azurerm_api_management_api.resume_api.name
  api_management_name = azurerm_api_management.apim.name
  resource_group_name = azurerm_resource_group.rg.name

  xml_content = <<XML
<policies>
    <inbound>
        <base />
        <cors allow-credentials="false">
            <allowed-origins>
                <origin>https://resume.technicalmind.cloud</origin>
            </allowed-origins>
            <allowed-methods preflight-result-max-age="600">
                <method>POST</method>
                <method>OPTIONS</method>
            </allowed-methods>
            <allowed-headers>
                <header>Content-Type</header>
                <header>Ocp-Apim-Subscription-Key</header>
            </allowed-headers>
        </cors>
        <choose>
            <when condition='@(context.Request.Body != null &amp;&amp; context.Request.Body.As&lt;byte[]&gt;(preserveContent: true).Length &gt; 65536)'>
                <return-response>
                    <set-status code="413" reason="Payload Too Large" />
                    <set-header name="Content-Type" exists-action="override">
                        <value>application/json</value>
                    </set-header>
                    <set-body>{"message": "Request payload exceeds maximum size of 65,536 bytes.", "error_code": "PAYLOAD_TOO_LARGE"}</set-body>
                </return-response>
            </when>
        </choose>
        <rate-limit calls="5" renewal-period="60" />
        <set-header name="x-functions-key" exists-action="override">
            <value>{{func-crc-default-key}}</value>
        </set-header>
    </inbound>
    <backend>
        <base />
    </backend>
    <outbound>
        <base />
    </outbound>
    <on-error>
        <base />
        <choose>
            <when condition='@(context.LastError != null &amp;&amp; context.LastError.Reason == "OperationNotFound")'>
                <return-response>
                    <set-status code="405" reason="Method Not Allowed" />
                    <set-header name="Content-Type" exists-action="override">
                        <value>application/json</value>
                    </set-header>
                    <set-header name="Allow" exists-action="override">
                        <value>POST, OPTIONS</value>
                    </set-header>
                    <set-body>{"message": "Only POST requests are allowed.", "error_code": "METHOD_NOT_ALLOWED"}</set-body>
                </return-response>
            </when>
        </choose>
    </on-error>
</policies>
XML

depends_on = [
    azurerm_api_management_named_value.func_key
  ]
}
```

> [!NOTE]
> **Explicit `depends_on` block**: if the [name value](#8named-value--function-key-secret) is not explicitly configured as a dependency, the [deployment workflow](#deployment-pipeline) might attempt to create the policy before the **name value** is ready which will result in a critical error.

**Policy value rationale:**

| Protection | Value | Rationale |
| ------------ | ------- | ----------- |
| Rate limit | 5 calls / 60s | AI summarization is not a rapid-fire operation. 5 req/min allows comfortable human use while preventing scripted abuse |
| Payload size | 65,536 bytes | 10K char text + non-ASCII text + JSON key/overhead + encoding margin. Prevents abuse via massive payloads and supports non-latin languages which take more bandwidth per character even if they stay within the allowed length |
| CORS origin | `resume.technicalmind.cloud` | Only the legitimate frontend domain is allowed to make request to the `/summarize` API |
| Methods | POST, OPTIONS | POST for the API call, OPTIONS for CORS preflight |

##### 12. Product & Subscription

- **Azure APIM** Consumption SKU requires a product to manage subscriptions.
- The **subscription** is associated with the **product** (enforced), and the latter is in turn associated with the [API definition](#9api-definition). This way, the [frontend application](#frontend--html-css-javascript) can access the `/summarize` API through the *subscription key* configured at [deployment time](#deployment-pipeline).
- **Quota** — 100 calls per day per subscription (can only be set at **product** level)

```hcl
resource "azurerm_api_management_product" "resume_product" {
  product_id            = "resume-summarizer"
  api_management_name   = azurerm_api_management.apim.name
  resource_group_name   = azurerm_resource_group.rg.name
  display_name          = "Resume Summarizer"
  subscription_required = true
  approval_required     = false
  published             = true
}

resource "azurerm_api_management_product_policy" "example" {
  product_id          = azurerm_api_management_product.resume_product.product_id
  api_management_name = azurerm_api_management.apim.name
  resource_group_name = azurerm_resource_group.rg.name

  xml_content = <<XML
<policies>
    <inbound>
        <base />
        <quota calls="100" renewal-period="86400" />
    </inbound>
    <backend>
        <base />
    </backend>
    <outbound>
        <base />
    </outbound>
    <on-error>
        <base />
    </on-error>
</policies>
XML
}

resource "azurerm_api_management_product_api" "resume_product_api" {
  api_name            = azurerm_api_management_api.resume_api.name
  product_id          = azurerm_api_management_product.resume_product.product_id
  api_management_name = azurerm_api_management.apim.name
  resource_group_name = azurerm_resource_group.rg.name
}

resource "azurerm_api_management_subscription" "frontend_sub" {
  api_management_name = azurerm_api_management.apim.name
  resource_group_name = azurerm_resource_group.rg.name
  display_name        = "Frontend Resume App"
  product_id          = azurerm_api_management_product.resume_product.id
  state               = "active"
  allow_tracing       = false
}
```

> [!IMPORTANT]
> To [avoid secret leaking](#L54) the **subscription** must be set with `allow_tracing=false`.

#### [NEW] `outputs.tf`

Two outputs are configured to be used when the [frontend is deployed](#deployment-pipeline):

- `apim_resume_endpoint` is constructed from the actual deployed [**Azure APIM** gateway URL](#7-api-management-instance-consumption-sku), [API path](#9api-definition), and [operation template](#10-api-operation--post-summarize) — so is not assumed from [`var.apim_name`](../backend-resources/variables.tf#117) (this way if the **Azure APIM** name or region changes, the URL updates automatically).
- `apim_subscription_key` is marked `sensitive = true` so it is redacted from Terraform CLI output and plan logs. It is stored in the Terraform Cloud state (encrypted at rest). The *APIM subscription key* is still [not treated as a secret](#L53) for this deployment.

```hcl
output "apim_resume_endpoint" {
  description = "Full APIM gateway URL for the resume summarizer API operation."
  value       = "${azurerm_api_management.apim.gateway_url}/${azurerm_api_management_api.resume_api.path}${azurerm_api_management_api_operation.summarize.url_template}"
}

output "apim_subscription_key" {
  description = "Primary subscription key for the frontend APIM subscription."
  value       = azurerm_api_management_subscription.frontend_sub.primary_key
  sensitive   = true
}
```

---

### Python API

#### [MODIFY] `visitor-counter/requirements.in`

The `openai` SDK dependency must be added to the [function's `requirements.in`](../backend-resources/visitor-counter/requirements.in) to support the `/summarize` API's model calls :

```diff
# Uncomment to enable Azure Monitor OpenTelemetry
# Ref: aka.ms/functions-azure-monitor-python
# azure-monitor-opentelemetry

azure-functions
azure-data-tables
azure-identity
+openai
```

The [`requirements.txt` lockfile](../backend-resources/visitor-counter/requirements.txt) is regenerated via `uv pip compile requirements.in -o requirements.txt` to pin packages versions for reliability and security.

#### [MODIFY] `visitor-counter/function_app.py`

- The [new `resume_summarizer`](../backend-resources/visitor-counter/function_app.py#L111) function was added alongside the existing `visitor_counter`. The existing function was **not modified** — only new code was appended.
- As [mentioned above](#L37 ), the **Responses API** (`client.responses.create()`) is used instead of the Chat Completions API, providing a cleaner interface with `input=` and `instructions=` parameters and `response.output_text` for direct output access.

```python
# --- Shared environment variable handler ---
missing_env_var = []
missing_openai_env_var = []

def get_env_var(name: str) -> str:
    env_var = os.getenv(name)
    if not env_var:
        if name.startswith("AZURE_OPENAI"):
            missing_openai_env_var.append(name)
        else:
            missing_env_var.append(name)
    return env_var

openai_endpoint = get_env_var('AZURE_OPENAI_ENDPOINT')
openai_deployment = get_env_var('AZURE_OPENAI_DEPLOYMENT')

# --- Resume Summarizer Function ---
from azure.identity import DefaultAzureCredential, get_bearer_token_provider
from openai import AzureOpenAI
from functools import lru_cache

SYSTEM_PROMPT = """You are a professional resume reviewer. Given a resume text, produce a concise 
summary (3-5 sentences) highlighting the candidate's key qualifications, most relevant experience, 
and core technical skills. Be objective, professional, and focus on what makes this candidate stand out."""

MAX_RESUME_LENGTH = 10000

token_provider = get_bearer_token_provider(
    credential,
    "https://cognitiveservices.azure.com/.default"
)

@lru_cache(maxsize=1)
def get_openai_client() -> AzureOpenAI:
    return AzureOpenAI(
        azure_endpoint=openai_endpoint,
        azure_ad_token_provider=token_provider,
        api_version="2025-04-01-preview"
    )

@app.route(route="summarize", methods=["POST"], auth_level=func.AuthLevel.FUNCTION)
def resume_summarizer(req: func.HttpRequest) -> func.HttpResponse:
    """
    Accepts resume text via POST and returns an AI-generated summary
    using Azure OpenAI GPT-4.1 Nano via system-assigned managed identity.
    Uses the Responses API for streamlined model interaction.
    
    Parameters:
    req (func.HttpRequest): The HTTP request with JSON body { "resume_text": "..." }
    
    Returns:
    func.HttpResponse: JSON response { "summary": "..." } or error details.
    """
    logging.info('Resume summarizer function processed a request.')

    if missing_openai_env_var:
        return create_error_response(
            generic_client_message,
            f"Missing required environment variables: {', '.join(missing_openai_env_var)}",
            500,
            "ENV_VAR_MISSING"
        )

    try:
        req_body = req.get_json()
    except ValueError:
        return create_error_response(
            "Resume summarization request was malformed, please try again or contact support.",
            "Invalid JSON in request body",
            400,
            "INVALID_REQUEST_BODY"
        )

    if not isinstance(req_body, dict):
        return create_error_response(
            "Resume summarization request was malformed, please try again or contact support.",
            "Root JSON is not an object",
            400,
            "INVALID_REQUEST_BODY"
        )

    raw_resume_text = req_body.get('resume_text')

    if not isinstance(raw_resume_text, str):
        return create_error_response(
            "Resume summarization request must contain a valid string of characters.",
            "Invalid resume_text type",
            400,
            "INVALID_RESUME_TEXT"
        )

    resume_text = raw_resume_text.strip()
    if not resume_text:
        return create_error_response(
            "Resume summarization request cannot be empty.",
            "Empty resume_text field",
            400,
            "EMPTY_RESUME_TEXT"
        )

    if len(resume_text) > MAX_RESUME_LENGTH:
        return create_error_response(
            f"Resume summarization request must be {MAX_RESUME_LENGTH} characters or fewer.",
            f"Resume summarization request length {len(resume_text)} exceeds limit {MAX_RESUME_LENGTH}",
            400,
            "RESUME_TEXT_TOO_LONG"
        )

    try:
        client = get_openai_client()
        response = client.responses.create(
            model=openai_deployment,
            instructions=SYSTEM_PROMPT,
            input=resume_text,
            max_output_tokens=500,
            temperature=0.3
        )

    except Exception:
        return create_error_response(
            generic_client_message,
            "Failed to generate summary from Azure OpenAI",
            500,
            "OPENAI_API_FAILURE"
        )

    if response.status != "completed":
        reason = getattr(response.incomplete_details, "reason", "unknown")
        return create_error_response(
            "Failed to generate a complete summary. Please try again.",
            f"Model response status '{response.status}' (reason: {reason})",
            502,
            "OPENAI_INCOMPLETE_RESPONSE"
        )

    return func.HttpResponse(
        json.dumps({"summary": response.output_text}),
        status_code=200,
        mimetype="application/json"
    )
```

**Key design decisions:**

- The existing `credential = DefaultAzureCredential()` declared at module level is reused to authenticate with the `Azure OpenAI` resource using the function app's managed identity.
- `get_bearer_token_provider` is used to get a valid token from the Azure AI service.
- Used `functools.lru_cache` to cache the `AzureOpenAI` client, allowing for warn calls (when the function app is not idle) to reuse it (saving time). The first authentication call to Microsoft Foundry only occur after environment variable validation is complete so the worker doesn't crash during host initialization.
- The existing `create_error_response` helper and `generic_client_message` are reused to remain consistent with error handling through the whole project.
- All error responses use the default `exc_info=True` (inherited from `create_error_response`) for consistent server-side log traceability, matching the `visitor_counter` pattern.
- API requests must be made using a function key (authenticated function).
- Uses `POST` method only (not GET) since we're sending resume text to be processed.
- Input validation:
  - Only non-empty strings are allowed.
  - Only Valid JSON containing a valid object are allowed.
  - `resume_text` cannot exceed 10,000 characters.
- Output validation: check for `response.status != "completed"` to avoid returning incomplete or failed responses from the model.
- `temperature=0.3` is set for consistent, professional summaries.
- `max_output_tokens=500` is set to keep summaries concise and costs low.

---

### Frontend — HTML, CSS, JavaScript

#### [NEW] `frontend/resume/src/resume-summarizer/resume-summarizer.js`

A new JavaScript module for the summarizer form is added [following the same pattern as `visitor-counter.js`](../../frontend/resume/src/visitor-counter/visitor-counter.js) for API requests and error handling:

- Requests to the **Resume summarizer** backend are made by calling the **Azure APIM** gateway URL to enforce validations. The *subscription key* is sent via the `Ocp-Apim-Subscription-Key` header.
- The **Azure APIM** *subscription key* is obtained [after the backend is deployed](#deployment-pipeline) from the [`azurerm_api_management_subscription.frontend_sub` resource](#12-product--subscription).
- If the *subscription key* is not set, the error is handled gracefully to avoid displaying raw messages to users.
- Max length and empty strings are validated client side before sending requests the the **Azure APIM** gateway.
- Errors `405`, `413` and `429` (generated by the **Azure APIM** gateway) are handled with meaningful messages for users.
- Summaries are only display to users if a valid response is returned from the [`/summarize` API](#python-api)

```javascript
document.addEventListener("DOMContentLoaded", () => {
    const form = document.querySelector("#resume-summarizer-form");
    const textarea = document.querySelector("#resume-text-input");
    const button = document.querySelector("#summarize-btn");
    const resultContainer = document.querySelector("#summary-result");
    const charCounter = document.querySelector("#char-counter");
    
    const MAX_LENGTH = 10000;
    const REQUEST_TIMEOUT_MS = 30000;
    const API_ENDPOINT = typeof APIM_CONFIG !== "undefined" ? APIM_CONFIG.API_ENDPOINT : "";
    const APIM_SUBSCRIPTION_KEY = typeof APIM_CONFIG !== "undefined" ? APIM_CONFIG.SUBSCRIPTION_KEY : "";

    if (!form || !textarea || !button || !resultContainer || !charCounter) {
        return;
    }

    const setStatus = (message, className = "summary-error") => {
        const p = document.createElement("p");
        p.className = className;
        p.textContent = message;
        resultContainer.replaceChildren(p);
    };

    textarea.addEventListener("input", () => {
        const remaining = MAX_LENGTH - textarea.value.length;
        charCounter.textContent = `${remaining.toLocaleString()} characters remaining`;
        charCounter.style.color = remaining < 500 ? "#c0392b" : "#999";
    });

    form.addEventListener("submit", async (e) => {
        e.preventDefault();

        if (!APIM_SUBSCRIPTION_KEY) {
            setStatus("The app cannot communicate with the summarizer. Please contact support.");
            return;
        }

        const resumeText = textarea.value.trim();
        if (!resumeText) {
            setStatus("Please enter your resume text.");
            return;
        }

        if (resumeText.length > MAX_LENGTH) {
            setStatus(`Resume text exceeds maximum allowed length of ${MAX_LENGTH.toLocaleString()} characters.`);
            return;
        }

        button.disabled = true;
        button.textContent = "Summarizing...";
        setStatus("Analyzing your resume...", "summary-loading");

        try {
            const response = await fetch(API_ENDPOINT, {
                method: "POST",
                headers: {
                    "Content-Type": "application/json",
                    "Ocp-Apim-Subscription-Key": APIM_SUBSCRIPTION_KEY,
                },
                body: JSON.stringify({ resume_text: resumeText }),
                signal: AbortSignal.timeout(REQUEST_TIMEOUT_MS),
            });

            const contentType = response.headers.get("content-type") || "";
            const rawText = await response.text();
            let data = null;

            if (contentType.includes("application/json")) {
                try {
                    data = JSON.parse(rawText);
                } catch {
                    // Fall back to null if JSON parsing fails
                }
            }

            if (response.status === 405) {
                setStatus("Invalid request. Please try again");
                return;
            }

            if (response.status === 429) {
                setStatus("Too many requests. Please wait a moment and try again.");
                return;
            }

            if (response.status === 413) {
                setStatus("Your resume text is too long. Please shorten it and try again.");
                return;
            }

            if (!response.ok) {
                const errorDetail = data?.message || rawText || "Unknown server error";
                throw new Error(`Status: ${response.status}. Detail: ${errorDetail}`);
            }

            if (data?.summary) {
                const content = document.createElement("div");
                const heading = document.createElement("h3");
                const summary = document.createElement("p");

                content.className = "summary-content";
                heading.textContent = "Summary";
                summary.textContent = data.summary;

                content.append(heading, summary);
                resultContainer.replaceChildren(content);
            } else {
                setStatus("No summary was returned. Please try again.");
            }
        } catch (error) {
            console.error("Resume summarizer error:", error);

            if (error.name === "TimeoutError" || error.name === "AbortError") {
                setStatus("The request timed out. Please try again.");
            } else {
                setStatus("An error occurred while summarizing. Please try again later.");
            }
        } finally {
            button.disabled = false;
            button.textContent = "Summarize";
        }
    });
});
```

#### [MODIFY] `frontend/resume/index.html`

- Two script tags are added to `<head>`: [`config.js`](#new-configjs) loads `APIM_SUBSCRIPTION_KEY` and `APIM_ENDPOINT` so they can be used by `resume_summarizer.js`

```diff
    <script src="./src/visitor-counter/visitor-counter.js" defer></script>
+    <script src="./src/resume-summarizer/config.js" defer></script>
+    <script src="./src/resume-summarizer/resume-summarizer.js" defer></script>
</head>
```

- The **Resume summarizer** form section is placed between `</main>` and `<footer>`:

```html
    <section class="resume-summarizer-section">
        <div class="resume-summarizer-container">
            <h2>AI Resume Summarizer</h2>
            <p class="summarizer-description">Paste a resume below and get an AI-powered professional summary.</p>
            <form id="resume-summarizer-form">
                <textarea
                    id="resume-text-input"
                    placeholder="Paste your resume text here..."
                    maxlength="10000"
                    rows="8"
                ></textarea>
                <div class="summarizer-controls">
                    <span id="char-counter" class="char-counter">10,000 characters remaining</span>
                    <button type="submit" id="summarize-btn">Summarize</button>
                </div>
            </form>
            <div id="summary-result" aria-live="polite" aria-atomic="true"></div>
        </div>
    </section>
```

#### [MODIFY] `frontend/resume/src/styles/styles.css`

- New styles are appended for the [`resume-summarizer-section` section](#L907), which are designed to match the existing minimalistic aesthetic of the **Cloud Resume** application:

```css
/* --- Resume Summarizer --- */
.resume-summarizer-section {
    background-color: #f7f7f7;
    padding: 30px 0;
}

.resume-summarizer-container {
    max-width: 1000px;
    margin: 0 auto;
    padding: 25px 30px;
    background-color: #fff;
    border-radius: 4px;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
}

.resume-summarizer-container h2 {
    font-size: 20pt;
    font-weight: 600;
    margin-top: 0;
    margin-bottom: 5pt;
}

.summarizer-description {
    font-size: 10pt;
    color: #777;
    margin-bottom: 15pt;
}

#resume-text-input {
    width: 100%;
    padding: 12px;
    font-family: "Source Code Pro", monospace;
    font-size: 10pt;
    border: 1px solid #ddd;
    border-radius: 3px;
    resize: vertical;
    min-height: 120px;
    box-sizing: border-box;
    transition: border-color 0.2s ease;
}

#resume-text-input:focus {
    outline: none;
    border-color: #999;
}

.summarizer-controls {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: 10px;
}

.char-counter {
    font-size: 8pt;
    color: #999;
}

#summarize-btn {
    font-family: Raleway, sans-serif;
    font-size: 10pt;
    font-weight: 600;
    padding: 8px 24px;
    background-color: #333;
    color: #fff;
    border: none;
    border-radius: 3px;
    cursor: pointer;
    transition: background-color 0.2s ease;
}

#summarize-btn:hover {
    background-color: #555;
}

#summarize-btn:disabled {
    background-color: #aaa;
    cursor: not-allowed;
}

.summary-content {
    margin-top: 20px;
    padding: 15px;
    background-color: #fafafa;
    border-left: 3px solid #333;
    border-radius: 2px;
}

.summary-content h3 {
    font-size: 12pt;
    font-weight: 600;
    margin-top: 0;
    margin-bottom: 8pt;
}

.summary-content p {
    font-size: 10pt;
    line-height: 1.6;
    color: #444;
    margin: 0;
    white-space: pre-line;
}

.summary-loading {
    margin-top: 15px;
    font-size: 10pt;
    color: #777;
    font-style: italic;
}

.summary-error {
    margin-top: 15px;
    font-size: 10pt;
    color: #c0392b;
}

@media (max-width: 800px) {
    .resume-summarizer-container {
        margin: 0 10px;
        padding: 20px 15px;
    }
}

@media (max-width: 500px) {
    .summarizer-controls {
        flex-direction: column;
        align-items: stretch;
        gap: 8px;
    }

    .char-counter {
        text-align: right;
    }

    #summarize-btn {
        width: 100%;
    }
}
```

### Deployment Pipeline

To avoid the manual copying of the **Azure APIM** gateway URL and its associated *subscription key* into [`resume-summarizer.js`](#new-frontendresumesrcresume-summarizerresume-summarizerjs), the [GitHub Actions frontend workflow](../../../cloud-resume-challenge/.github/workflows/deploy-frontend.yml#L62-L95) was modified to automate this task by:

1. Exposing the **Azure APIM** gateway URL and *subscription key* as [Terraform outputs](#new-outputstf).
2. Fetching those outputs in the [frontend deployment workflow](../../../cloud-resume-challenge/.github/workflows/deploy-frontend.yml#L62-L69).
3. Generating a [runtime configuration file](#new-configjs) that the **Resume Summarizer** JavaScript module consumes making the values available.

```mermaid
sequenceDiagram
    participant BE as Backend Workflow<br/>(deploy-backend.yml)
    participant TFC as Terraform Cloud<br/>(backend workspace)
    participant FE as Frontend Workflow<br/>(deploy-frontend.yml)
    participant AZ as Azure Storage<br/>($web container)

    BE->>TFC: terraform apply<br/>(creates APIM, subscription)
    TFC-->>TFC: Stores outputs:<br/>apim_resume_endpoint<br/>apim_subscription_key (sensitive)
    Note over FE: Triggered on push to main
    FE->>TFC: Fetch outputs via<br/>terraform-cloud-outputs-action
    TFC-->>FE: Returns output values<br/>(sensitive values auto-masked)
    FE->>FE: Generate config.js with<br/>injected endpoint + key
    FE->>AZ: Upload frontend files<br/>(including generated config.js)
    FE->>AZ: Purge CDN cache
```

#### [NEW] `config.js`

The file `frontend/resume/src/resume-summarizer/config.js` is **only generated at deployment time** by the [GitHub Actions workflow](../../../cloud-resume-challenge/.github/workflows/deploy-frontend.yml#L70-L95), so it will not exist in the repository (is added to [`.gitignore`](../../../cloud-resume-challenge/.gitignore#L6) to avoid accidental committing).

`config.js` content looks like this:

```javascript
// Auto-generated at deployment time — do not edit manually or commit to repository.
// See deploy-frontend.yml for the generation step.
const APIM_CONFIG = Object.freeze({
    API_ENDPOINT: "https://apim-crc-prod-001.azure-api.net/resume-summarizer/summarize",
    SUBSCRIPTION_KEY: "abc123..."
});
```

`Object.freeze` prevents accidental runtime mutation. The values are injected using the `sed` command when the [workflow runs](#step-2-generate-configjs).

#### [MODIFY] `deploy-frontend.yml`

Two new steps are added to the `setup_resume_files` job, before the existing **Upload static site files to Azure Storage** step:

##### Step 1: Fetch backend Terraform outputs

- This fetches all outputs from the backend workspace. Sensitive outputs (like `apim_subscription_key`) are automatically masked in the workflow logs by `hashicorp-forge/terraform-cloud-action/outputs@v1`.
- The workflow must be modified so it is properly authenticated to **Terraform Cloud** and it can access the outputs.

```yaml
      - name: Fetch backend Terraform outputs
        id: backend-outputs
        uses: hashicorp-forge/terraform-cloud-action/outputs@v1
        with:
          token: ${{ secrets.TF_API_TOKEN_BACKEND }}
          organization: azure-terraform-labs
          workspace: azure-cloud-resume-challenge-backend-prod
```

##### Step 2: Generate config.js

- The `${{ }}` expressions reference the values [fetched in the previous step](#step-1-fetch-backend-terraform-outputs) so they can used to generate `config.js`.
- The template uses placeholder tokens (`__APIM_ENDPOINT__`, `__APIM_KEY__`) that are replaced by `sed`. This avoids shell escaping issues that could arise from embedding the values directly in the heredoc.

```yaml
      - name: Generate resume summarizer config
        env:
          APIM_ENDPOINT: ${{ fromJSON(steps.backend-outputs.outputs.workspace-outputs-json).apim_resume_endpoint }}
          APIM_KEY: ${{ fromJSON(steps.backend-outputs.outputs.workspace-outputs-json).apim_subscription_key }}
        run: |
          if [ -z "$APIM_ENDPOINT" ]; then
            echo "Error: APIM_ENDPOINT Terraform output is missing or empty." >&2
            exit 1
          fi

          if [ -z "$APIM_KEY" ]; then
            echo "Error: APIM_KEY Terraform output is missing or empty." >&2
            exit 1
          fi

          cat > ./frontend/resume/src/resume-summarizer/config.js << 'TEMPLATE'
          // Auto-generated at deployment time — do not edit manually or commit to repository.
          // See deploy-frontend.yml for the generation step.
          const APIM_CONFIG = Object.freeze({
              API_ENDPOINT: "__APIM_ENDPOINT__",
              SUBSCRIPTION_KEY: "__APIM_KEY__"
          });
          TEMPLATE
          sed -i "s|__APIM_ENDPOINT__|${APIM_ENDPOINT}|g" ./frontend/resume/src/resume-summarizer/config.js
          sed -i "s|__APIM_KEY__|${APIM_KEY}|g" ./frontend/resume/src/resume-summarizer/config.js
```

## Future improvements

- Monitoring should be set for:
  - TPM, RPM  and budget for OpenAI deployment.
  - `rate-limit` and `quota` exhaustion for APIM.
- Content safety management.
- Consider using key vault to store function key to be use by azure apim via managed identity, this way there’s no need for the value to be stored in terraform state outside of azure
- I think for the outbound IP whitelisting of the azure APIM instance to be done in the function app network settings (closing the gap in case of function key exposure), I need to upgrade as consumptions SKU doesn’t support static IPs. Also, it would be necessary to bring visitor_counter into the azure APIM because it uses the same function app. Region-level whitelisting of Azure datacenter could be explored as well if security requirements allow for it.
- Enabling the `stream` feature in the OpenAI Responses API to avoid making the user wait for the finished summarization process before visualization.
