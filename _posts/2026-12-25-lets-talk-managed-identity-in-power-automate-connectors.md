---
title: "Let's talk Managed Identity in Power Automate Connectors"
date: 2026-12-25T20:15:00+01:00
author: Jan Hajek
categories:
  - Microsoft
  - Microsoft Power Platform
tags:
  - Power Automate
  - Authentication
  - Managed Identity
---

This one is going to be fun. Recently, I got to work on an incident with a large enterprise customer which involved switching custom connectors from client secret based authorization code authentication to managed identity in Power Automate. Let's dive in.

<!-- more -->

> Dislaimer: This article isn't just about the December case, but is fairly general and touches a lot of experiences from past few years.

I will start with some initial context. We build, maintain and distribute dozens of custom connectors across many different tenants. All of these custom connectors are distributed in their own managed solutions. Most of the connectors support both authorization code (delegated auth) and client credentials (application auth). The connectors are shared and the authorization code client credentials are shared between customers (by design, give me a chance to explain).

## Shared client credentials

When designing the deployment of custom connectors, many of our concerns were around app registrations. We have the standard setup, a backend app registration (which is either ours or sometimes third party) and a client one. The client is either a PCF, Power Automate and others. PCFs are basically credential-less, because they run on the client (usually in [brokered token model](https://hajekj.net/2025/04/28/using-entra-authentication-in-power-apps-pcfs-and-client-scripts/) with nested app authentication - NAA to replace it eventually), while the Power Automate ones require some form or client credentials for the [authorization code flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow).

Years ago, when we made this, we decided on the following setup: for Power Automate, there will be a shared client application with shared client credentials (client secret). This means, that the solution with the connectors has hardcoded both client ID and client secret. Now some of you might start swearing at me, but it made a lot of sense back then (let me explain).

First off - this application is only used for delegated authentication, it has no application permissions whatsoever. This means, that the attacker can obtain a valid token for the client application in the tenant, but the token should have absolutely 0 permissions in the tenant. This obviously depends on the configuration of the apps you send the token to. It can be dangerous, but at the time, the benefit outweighted the potential damage.

> And to be clear, when using client credentials (eg. application auth), these credentials always have to be customer specific and are never shared, for the obvious reasons.

### Getting app consent is complicated, getting app registration is sometimes impossible

Start with [You can't do that because "... we said so"](https://blog.networg.com/2023/10/16/you-cant-do-that-because-we-said-so-part-1/). We have hit so many walls and obstacles with just trying to do things the best way, that we had to resort to compromises. Getting an app consent in some companies is process for weeks, getting an app registration is process for months. And when you are working on a project which the customer needed yesterday... I am sure you get what I mean.

### Distribution of custom connectors

I think Microsoft makes the process so hard and complicated for ISVs overall (yeah, more on that below). We had so many incidents in the past years with shipping custom connectors via solutions... Starting with missing headers like `x-ms-environment-id` (MS finally acked and fixed it this month after 4+ years) in connector calls. Through losing the configured connector credentials during solution upgrades - we were advised to switch to environment variables (unfortunately, the secret ones from Key Vault didn't work with connectors)... and try to get a Key Vault provisioned in Azure for the project... (the last bit has fairly changed over the past years and now it's usually easier, but still quite lengthy)

Second issue is, that the client credentials are fairly exposed. You can see them in solution layers, or environment variables, so it has quite a broad access scope. And it's not secure in that way at all.

### Alternative options

It is possible to generate a [per tenant client credentials](https://learn.microsoft.com/en-us/graph/api/resources/passwordcredential?view=graph-rest-1.0) (secret or certificate), but I can't really imagine getting this through some of the security departments, especially since it doesn't have any GUI surfaces and requires either PowerShell or Microsoft Graph. And not mentioning the ALM process...

## Managed Identity to the rescue?

Years ago, Microsoft introduced [Managed Identity in Azure](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview). The ability to go credential-less and rely on the underlying infrastructure/platform to provide you the credentials which you can use instead of secrets or certificates.

Along the way, we had Azure DevOps creating their own issuer (now [deprecated](https://devblogs.microsoft.com/devops/retirement-of-azure-devops-issuer-in-workload-identity-federation-service-connections/), switching to Entra ID's). Until finally, we got [Workload Identity Federation](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation). Short version of WIF is, that you can use your own issued and signed JWT (with OpenID Connect metadata and JWKS) instead of a static secret/certificate.

WIF is broadly used by [Nuget.org](https://learn.microsoft.com/en-us/nuget/nuget-org/trusted-publishing) or [NPM](https://docs.npmjs.com/trusted-publishers) for trusted publishing. And while it can be very broad and generic (accept any OIDC confirming provider's token), Microsoft-owned Nuget still has [no support for Azure DevOps/Entra](https://github.com/NuGet/NuGetGallery/issues/10957), and neither does GitHub's NPM - pun intended.

Managed Identity slowly made its way to Power Platform as well. We have support for [Managed Identity in plugins](https://learn.microsoft.com/en-us/power-platform/admin/set-up-managed-identity) (mind the [ALM part](https://www.tompivny.com/posts/alm-of-managed-identities-for-dataverse-plug-ins/)). And earlier this year, we got [support for Power Automate connectors](https://learn.microsoft.com/en-us/connectors/custom-connectors/azure-active-directory-authentication) (notice that the generic Power Platform MI page says nothing about Power Automate...).

## Setting it up in your environment

Just follow the [guide](https://learn.microsoft.com/en-us/connectors/custom-connectors/azure-active-directory-authentication), it is pretty self explanatory, until...

### Managed Identity across environments

When you deploy a connector with Managed Identity to a new environment, it gets its own unique identifier. This identifier is then used in the Subject (`sub`) claim which is then verified when trying to use it as the client assertion (the equivalent of a client secret).

It roughly looks like this: `/eid1/c/pub/t/I3gNEwXxiEW8hrreOH7XeQ/a/k972yLpWjkypg7DpMYfrNA/france-001_talxis-5ftalxis-5fconnectors-5fsts-5fb9345d55c05f292f` - the part behind `t` is [base64url](https://learn.microsoft.com/en-us/dotnet/api/system.buffers.text.base64url?view=net-9.0) encoded tenant ID (your environment's tenant), `a` is base64url encoded application ID (the first party app issuing the token) and the last part is the unique ID of the custom connector.

When setting up the federated credentials, you had to explicitly provide the subject, which ment that with every new environment, you would have to add another value (or even worse, open a ticket, to have someone do that). To avoid this, there's a preview of [flexible credentials](https://learn.microsoft.com/en-us/entra/workload-id/workload-identities-flexible-federated-identity-credentials?tabs=github) which allows you to use wildcards in the subject. This allows you enable trust for all environment issued tokens in the tenant or scope to some specific ones without hitting some of the limits mentioned below. And since it can be only used in delegated auth scenarios, I would consider it okay-ish.

### Managed Identity in multi-tenant scenarios

The [first paragraph in the docs](https://learn.microsoft.com/en-us/connectors/custom-connectors/azure-active-directory-authentication#managed-identity-authentication) says *It's also important to note that this feature needs the client application to be a single tenant application.* But that's not entirely correct. But let's start with some Entra constrains.

You can use wildcard with the subject, however, an important bit of the setup is also the issuer (`iss`). The issuer is the authority which "minted" the token (Entra, GitHub Actions, ...). For Entra, it is like `https://login.microsoftonline.com/<tenant-id>/v2.0`. This means that for every tenant, the issuer is unique. So in order for this to work, you would have to explicitly add every single tenant there. It is possible, and it will work, until you hit number [20](https://learn.microsoft.com/en-us/graph/api/resources/federatedidentitycredentials-overview?view=graph-rest-1.0#design-considerations). You can add up to 20 federated credentials to an app. Why is this limit in place? I have a slight idea - to prevent doing exactly the same thing we did with the client secret in connector solutions.

Basically, anyone who is able to obtain/intercept the MI token, can then use it as easily as client secret. This means that we would end up being able to obtain application token for your app in any of the consented tenants just like with shared client credentials. So just a bit more security through obscurity.

## Our approach

What we ended up doing, is building our own connect auth proxy for the delegated auth scenario. It sounds complex, but is fairly simple.

It implements two endpoint `/{tenantId}/oauth2/authorize` and `/{tenantId}/oauth2/token`. If you hit the authorize endpoint, it just redirects you to Entra sign in page, which then returns you back to Power Automate directly. After that, the API Hub (the thing handling auth and custom connectors for Power Automate) attempts to redeem the authorization code for access and refresh tokens. It hits our endpoint, receives the `client_assertion` which is effectively the MI token. We take it, validate the token (the standard OIDC stuff - signature, issuer, expiration, tenant, ...). If everything is okay and matches the expected, we replace the MI assertion with our own (either certificate or the actual MSI) and proxy the request so our service returns the direct Entra response.

This allows us to do a few things - first since we act as a proxy and hold the actual keys which the third party environment never gets a hold of, we don't expose anything sensitive to the environment. Second, we can decide which grant types we allow to pass through (effectively just `authorization_code` and `refresh_token`), the problem with accessing another tenant as an application is gone.

When someone doesn't want to proxy through our connector, they can opt in to use standard client credentials auth, bring their own app registration and use that (only for app auth though).

## Wrap up

We piloted this setup with a single connector so far, to make sure we don't break everything at once, and will slowly move the rest of the connectors to this setup over the coming weeks. While the solution with embedded credentials wasn't the best, I think it was the only viable one at the time (we had quite a lot of arguments about the setup internally). Moving everything to MI and credential-less (or at least where possible) is not a super smooth journey, especially with some of the hickups we are facing, but it is worth the added security.

In the next articles, I will probably cover some more aspects of using MI with Power Platform and development in general.