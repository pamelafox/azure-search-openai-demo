# RAG chat: Deploying on Azure Container Apps

Due to [a limitation](https://github.com/Azure/azure-dev/issues/2736) of the Azure Developer CLI (`azd`), there can be only one host option in the [azure.yaml](../azure.yaml) file.
By default, `host: containerapp` is used and `host: appservice` is commented out.

However, if you have an older version of the repo, you may need to follow these steps to deploy to Container Apps instead, or you can stick with Azure App Service.

To deploy to Azure Container Apps, please follow the following steps:

1. Comment out `host: appservice` and uncomment `host: containerapp` in the [azure.yaml](../azure.yaml) file.

2. Login to your Azure account:

    ```bash
    azd auth login
    ```

3. Create a new `azd` environment to store the deployment parameters:

    ```bash
    azd env new
    ```

    Enter a name that will be used for the resource group.
    This will create a new folder in the `.azure` folder, and set it as the active environment for any calls to `azd` going forward.

4. Set the deployment target to `containerapps`:

    ```bash
    azd env set DEPLOYMENT_TARGET containerapps
    ```

5. (Optional) This is the point where you can customize the deployment by setting other `azd1 environment variables, in order to [use existing resources](docs/deploy_existing.md), [enable optional features (such as auth or vision)](docs/deploy_features.md), or [deploy to free tiers](docs/deploy_lowcost.md).
6. Provision the resources and deploy the code:

    ```bash
    azd up
    ```

    This will provision Azure resources and deploy this sample to those resources, including building the search index based on the files found in the `./data` folder.

    **Important**: Beware that the resources created by this command will incur immediate costs, primarily from the AI Search resource. These resources may accrue costs even if you interrupt the command before it is fully executed. You can run `azd down` or delete the resources manually to avoid unnecessary spending.

## Custom domains

You can bind a domain that you own, such as `chat.example.com`, to the deployed container app instead of sharing its generated `*.azurecontainerapps.io` URL. Configure the domain **after** deploying the app, because DNS validation requires the deployed endpoint.

The steps below use the Azure portal and a free managed TLS certificate. You need permission to update the container app and its Container Apps environment, and to manage DNS records for your domain. Managed certificates require public HTTP ingress reachable by the certificate authority; this procedure is not for [private deployments](deploy_private.md). For private apps or other certificate requirements, see [custom domains with your own certificate](https://learn.microsoft.com/azure/container-apps/custom-domains-certificates).

### Add the domain and certificate

1. Complete the deployment steps above and verify that the app works at its generated URL. If you have multiple `azd` environments, select the intended environment with `azd env select <environment-name>`. Retrieve its resource group and endpoint:

    ```bash
    azd env get-value AZURE_RESOURCE_GROUP
    azd env get-value BACKEND_URI
    ```

2. In the [Azure portal](https://portal.azure.com), open that resource group and select the **backend container app**, not the Container Apps environment. The app has the tag `azd-service-name: backend`. Under **Networking > Ingress**, confirm that HTTP ingress accepts external traffic. This sample uses target port `8000`; keep that port and leave **Allow insecure connections** disabled.

3. Open **Networking > Custom domains**, select **Add custom domain**, and choose **Managed certificate**. Enter the hostname without `https://` or a path. Choose **CNAME** for a subdomain such as `chat.example.com`, or **A record** for an apex domain such as `example.com`.

4. At your DNS provider, create the corresponding pair of records below. Copy the target and domain verification code from the portal's **Domain validation** section; do not use the example hostname as your actual target.

    | Domain | Record type | Host/name in the `example.com` zone | Value |
    | --- | --- | --- | --- |
    | `chat.example.com` | CNAME | `chat` | The app's generated hostname, for example `ca-backend-abc.<environment>.<region>.azurecontainerapps.io` |
    | `chat.example.com` | TXT | `asuid.chat` | The domain verification code shown in the portal |
    | `example.com` | A | `@` | The Container Apps environment's IP address shown in the portal |
    | `example.com` | TXT | `asuid` | The domain verification code shown in the portal |

    Use only the two rows for your chosen domain type. DNS providers differ in whether they expect a relative name (`chat`) or a fully qualified name (`chat.example.com`). The CNAME value must be a hostname, not a URL with `https://` or a trailing slash.

5. Allow the DNS changes to propagate, then select **Validate** in the portal. Once validation succeeds, select **Add**. Certificate issuance can take several minutes; wait until the domain's status is **Secured**.

6. If authentication is enabled, complete the [redirect URI configuration](#authentication-on-a-custom-domain) below. Visit `https://chat.example.com` (or your chosen domain), confirm that the browser accepts its HTTPS certificate, and test a chat request and its citations.

For the full portal walkthrough and an Azure CLI alternative, see [custom domains and free managed certificates](https://learn.microsoft.com/azure/container-apps/custom-domains-managed-certificates).

### Authentication on a custom domain

If you [enabled authentication](login_and_acl.md), register the new redirect URIs before signing in through the custom domain:

1. Run `azd env get-value AZURE_CLIENT_APP_ID` to identify the **client** app registration.
2. In **Microsoft Entra ID > App registrations**, open that registration and select **Authentication**.
3. Add the following URIs under the corresponding platform, replacing `chat.example.com` with your domain. Retain the existing generated-hostname and localhost redirect URIs.

    | Platform | Redirect URI |
    | --- | --- |
    | Single-page application (SPA) | `https://chat.example.com/redirect` |
    | Web | `https://chat.example.com/.auth/login/aad/callback` |

4. Save the changes, then test sign-in and sign-out at the custom URL. An `AADSTS50011` error usually means the redirect URI does not match an entry in this registration.

**Important:** The postprovision hook runs [scripts/auth_update.py](../scripts/auth_update.py), which replaces the redirect URI lists using `BACKEND_URI`. Provisioning sets that value to the generated endpoint, not the custom domain. After `azd provision` or `azd up`, re-add the custom-domain redirect URIs, or adapt that script to retain them in your deployment workflow. Changing `BACKEND_URI` alone does not create DNS records, bind a hostname, or issue a certificate.

### Best practices and troubleshooting

* **Keep DNS pointed directly at Container Apps.** For a managed certificate, a subdomain's CNAME must point directly to the app's generated hostname. Intermediate CNAMEs or a DNS proxy/CDN can prevent certificate issuance and renewal. For example, use DNS-only mode rather than proxying the record through Cloudflare.
* **Check certificate requirements.** If your domain has CAA records, allow DigiCert with `0 issue digicert.com`. The app must remain running and reachable by the certificate authority for issuance and automatic renewal. See the [managed certificate requirements](https://learn.microsoft.com/azure/container-apps/custom-domains-managed-certificates#free-certificate-requirements).
* **Keep the verification TXT record.** Check the `asuid` record name and value if validation fails, and allow time for DNS propagation before retrying. Keep the record after validation to help prevent another app from claiming the domain.
* **Plan for reprovisioning.** This sample's [Container Apps template](../infra/core/host/container-app.bicep) does not declare custom-domain bindings or managed certificates. Do not assume portal changes are preserved by `azd provision` or `azd up`: check the binding afterward and reapply it if needed. For repeatable infrastructure deployments, extend your templates to manage the certificate and ingress `customDomains` settings after DNS validation. The deployment sequencing is discussed in [Azure/azure-dev#1765](https://github.com/Azure/azure-dev/issues/1765).
* **Remove stale DNS records when deleting the app.** `azd down` does not remove records you created at your DNS provider. Remove those records when retiring the deployment to avoid dangling DNS entries.

## Customizing Workload Profile

The default workload profile is Consumption. If you want to use a dedicated workload profile like D4, please run:

```bash
azd env set AZURE_CONTAINER_APPS_WORKLOAD_PROFILE D4
```

For a full list of workload profiles, please check [the workload profile documentation](https://learn.microsoft.com/azure/container-apps/workload-profiles-overview#profile-types).
Please note dedicated workload profiles have a different billing model than Consumption plan. Please check [the billing documentation](https://learn.microsoft.com/azure/container-apps/billing) for details.

## Private endpoints

Private endpoints is still in private preview for Azure Container Apps and not supported for now.
