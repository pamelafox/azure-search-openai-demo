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

## Add a custom domain

Deploy the sample first so Azure assigns a hostname to the Container App. You'll need a domain you own, access to its DNS settings, and publicly reachable HTTP ingress for a managed certificate.

1. In the Azure portal, open the Container App that hosts the backend. Under **Networking > Custom domains**, select **Add custom domain**, choose **Managed certificate**, and enter your domain.
2. At your DNS provider, add the routing and ownership verification records shown in the portal. For example, if your DNS zone is `contoso.com`:

    | Domain | Routing record | Ownership verification record |
    | --- | --- | --- |
    | `chat.contoso.com` (subdomain) | `CNAME` at `chat` pointing directly to the Container App's generated hostname | `TXT` at `asuid.chat` with the verification code shown in the portal |
    | `contoso.com` (apex domain) | `A` at `@` pointing to the Container Apps environment's IP address | `TXT` at `asuid` with the verification code shown in the portal |

3. In the portal, select **Validate**, then **Add**. Once the domain shows **Secured**, open it over HTTPS and verify that the chat app loads.
4. If you enabled [login](login_and_acl.md), add the custom hostname's Web redirect URI to the Microsoft Entra client app registration (for example, `https://chat.contoso.com/.auth/login/aad/callback`). Test sign-in on the new hostname. The sample's post-provision auth script updates redirect URIs using `BACKEND_URI`, so recheck the custom entry after re-provisioning.

If validation fails, allow time for DNS changes to propagate and check that the records match the portal. For a subdomain, don't proxy the CNAME or point it at an intermediate hostname: the direct record is required for managed certificate issuance and renewal. If your root domain uses CAA records, make sure they allow DigiCert.

See Microsoft Learn for the [managed certificate requirements and Azure CLI steps](https://learn.microsoft.com/azure/container-apps/custom-domains-managed-certificates) or for [using your own certificate](https://learn.microsoft.com/azure/container-apps/custom-domains-certificates).

## Customizing Workload Profile

The default workload profile is Consumption. If you want to use a dedicated workload profile like D4, please run:

```bash
azd env set AZURE_CONTAINER_APPS_WORKLOAD_PROFILE D4
```

For a full list of workload profiles, please check [the workload profile documentation](https://learn.microsoft.com/azure/container-apps/workload-profiles-overview#profile-types).
Please note dedicated workload profiles have a different billing model than Consumption plan. Please check [the billing documentation](https://learn.microsoft.com/azure/container-apps/billing) for details.

## Private endpoints

Private endpoints is still in private preview for Azure Container Apps and not supported for now.
