# Deploying a Linux Python Web App with Azure CLI

## Objective

Create a Linux App Service plan and a Python web app with Azure CLI, then verify the web app is running at its default domain.

## Resources Created

- App Service plan `demoserviceplan` in East US, Linux, Basic B1 tier, 1 instance
- Web app `demowebapposa` on Linux with the Python 3.13 runtime stack
- Default domain `demowebapposa.azurewebsites.net`

![Resource group resources](images/01-resource-group-resources.png)

## Implementation

### 1. Create the App Service plan

Created the Linux App Service plan `demoserviceplan` with Azure CLI on the Basic B1 SKU.

![Create App Service plan](images/02-create-app-service-plan.png)

### 2. Create the web app

Created the web app `demowebapposa` on `demoserviceplan` with Azure CLI, using the Python 3.13 runtime.

![Create web app](images/03-create-web-app.png)

### 3. Review the web app in the Azure Portal

Opened `demowebapposa` in the Azure Portal and confirmed the Running status, Linux operating system, Python 3.13 runtime stack, Basic B1 plan, and default domain.

![Web app overview](images/04-web-app-overview.png)

## Validation

Opened `demowebapposa.azurewebsites.net` in a browser. The page confirmed the web app is running and waiting for content, built with Python, over HTTPS.

![Web app running](images/05-web-app-running.png)

## Key Learnings

- Creating a Linux App Service plan with Azure CLI
- Deploying a Python web app to Azure App Service
- App Service plan tiers and runtime stack selection
- Verifying a web app at its default Azure domain
