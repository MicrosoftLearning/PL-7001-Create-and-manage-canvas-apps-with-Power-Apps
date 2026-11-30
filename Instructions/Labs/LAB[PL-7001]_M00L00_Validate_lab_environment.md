---
lab:
  title: 'Lab 0: Validate lab environment'
  module: 'Module 0: Course Introduction'
  description: In this exercise, you will verify that you can access Power Apps.
  duration: 10 minutes
  level: 100
  islab: true
  primarytopics:
    - Power Apps
---

# Practice Lab 0 - Validate lab environment

> [!IMPORTANT]
> In a hosted lab, use the Microsoft 365 account and tenant provided by your Authorized Lab Host. Changes in the tenant persist even if the virtual machine resets. If you're working independently, use an approved training tenant and a work or school account with OneDrive for Business, SharePoint, Teams, and [Power Apps licensing for Dataverse-backed apps](https://learn.microsoft.com/power-platform/admin/pricing-billing-skus). Creating a Trial environment doesn't grant these services or licenses.

## WWL Tenants - Terms of Use

If you are being provided with a tenant as a part of an instructor-led training delivery, please note that the tenant is made available for the purpose of supporting the hands-on labs in the instructor-led training.

Tenants should not be shared or used for purposes outside of hands-on labs. The tenant used in this course is a trial tenant and cannot be used or accessed after the class is over and are not eligible for extension.

Tenants must not be converted to a paid subscription. Tenants obtained as a part of this course remain the property of Microsoft Corporation and we reserve the right to obtain access and repossess at any time.

## Exercise 1 – Access Microsoft Power Platform

In this exercise, you will verify that you can access Power Apps.

### Task 1.1 – Select or create a lab environment

Use the dedicated environment supplied by your lab host or administrator if it is **Ready**, has Dataverse, and allows you to create tables and other lab resources. It may be named **Dev One**. If its type is **Developer**, use it only if it is a **Managed Environment** and your lab account has the licenses needed to run the apps. Don't use the tenant's default or a production environment.

For either setup path, if **Block unmanaged customizations** is enabled, ask your lab host or administrator for a suitable lab environment rather than changing organization policy.

If you have a suitable environment, skip to Task 1.2. Otherwise, use a work or school account with a [qualifying license](https://learn.microsoft.com/power-platform/admin/create-environment#who-can-create-environments) in a tenant that permits standard Trial creation. If you can't create a Trial, ask your lab host or administrator to provide a lab environment.

1. In the [Power Platform admin center](https://admin.powerplatform.microsoft.com/manage/environments), select **New**. Set **Type** to **Trial**, choose a **Macro Region Geography**, and enter `PL-7001 labs` or another unique name.
1. Expand **Change default settings**. Leave **Make this a Managed Environment** set to **No**, set **Add a Dataverse data store?** to **Yes**, and select **Next**.
1. Choose a language and currency. Select the **Security group** specified by your administrator, or **None** if permitted in your training tenant. Leave **Deploy sample apps and data?** set to **No**, then select **Save**.
1. Wait until the environment is **Ready** and shows **Dataverse: Yes**. A [standard Trial](https://learn.microsoft.com/power-platform/admin/trial-environments) lasts 30 days.

### Task 1.2 – Sign in to the maker portal

1. Open the [Power Apps maker portal](https://make.powerapps.com) and sign in with your lab account. For hosted labs, find the credentials in the **Resources** tab.
1. If this is your first sign-in, follow the **Get started** prompts.
1. In the environment selector in the upper-right corner, select the environment you confirmed or created in Task 1.1. Use this same **lab environment** throughout the course.

### Task 1.3 – Update browser

Applying the latest updates to the browser prevents issues in the next lab when building apps.

1. Open **Microsoft Edge** browser .

1. Select the **Commands (...)** in the top right of the browser, select **Help and feedback**, and select **About Microsoft Edge**.

1. Apply updates and restart the browser if necessary.
