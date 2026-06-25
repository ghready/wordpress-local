# Setting up the Projects

## Pre-requisites

```
az acr create --name acrname -g rg-acr-resourcegroup --sku basic
```

The name of the registry created will need to be added as a GitHub secret to the repo. 

# Setting Up GitHub Connections

Create an App Registration in Azure Entra ID for your GitHub Project. 

> Note down the Client ID and Tenant ID from your App Registration, we'll need these to create the repository secrets for GitHub

Give the App Registration a meaningful Name - For example GitHub-PROJECT. See the documentation at

https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect

The GitHub App needs specific permissions to push images and deploy new apps to the environment

Assign the GitHub App Registration the `AcrPush` Role on the Azure Container Registry and `Contributor` Roles the resource group where the container apps is being deployed to.

You'll then need to Configure the App Registration for Federated Credentials for GitHub 

# GitHub Secrets

You'll need to create the following GitHub Repo secrets for the repository

```
AZURE_CLIENT_ID
AZURE_TENANT_ID
AZURE_SUBSCRIPTION_ID
AZURE_REGISTRY_NAME
```

![GitHub Secret](./docs/github-secrets.jpg "GitHub Secret")

## GitHub Environment
We'll configure one of more environments for deployment of the app to. The environments represent logical deployment targets and generally hold environment specific secret and variables. For this example, we'll create a development environment. The exact name of the environment must match the environment name in the .\github\workflows\deploy-dev.yml

We'll set variables for the development environment

```
RESOURCE_GROUP
APP_NAME
```

![GitHub Environment](./docs/github-environment.jpg "GitHub Environment")

## Building the solution 

In this template, checking into the main branch results in a docker build actio taking place. A successfuly image is tagged with the Git SHA and pushed to the container registry. On successful completion of the build phase, the deploy-dev workflow is triggered which updates the container app.

