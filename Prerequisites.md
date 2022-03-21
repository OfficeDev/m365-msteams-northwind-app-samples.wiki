# Welcome to the best Microsoft Teams development lab ever !
For you to succeed from day 1, we'd like you to be well prepared 🚀.
Here are somethings you can set up before we do the labs. 

## Your set up

We are not talking about your work place set up 😁 but about your development device and what you'll need to install in it.
It could be your personal laptop, work laptop or a VM of your choice.

To complete labs 1-7, you will need:

- [NodeJS](https://nodejs.org/en/download/) version 16.14.2 tested
- A code editor of your choice, but if you ask us, we really like [Visual Studio Code](https://code.visualstudio.com/download)
- [ngrok](https://ngrok.com/download), which is a tunnelling program that allows you to access your local web server (running in NodeJS in this case) from the Internet. And we'll need this to test teams applications.

## Your Microsoft 365 tenant related prerequisites

- Get a (free!) Microsoft 365 tenant

If you don't yet have a tenant, please join the [Microsoft 365 Developer Program](https://developer.microsoft.com/microsoft-365/dev-program?WT.mc_id=m365-58890-cxa) to get a free one. Your tenant includes 25 [E5 user licenses](https://www.microsoft.com/microsoft-365/enterprise/compare-office-365-plans) and can be renewed as long as you keep developing!

Click "Join now" to begin.
![Signup](https://github.com/OfficeDev/TeamsAppCamp1/blob/main/Labs/Assets/01-003-JoinM365DevProgram1.png?raw=true)

Log in with any Microsoft personal or work and school account, enter your information, and click "Next". You will have an opportunity to choose what kind of "sandbox" you want; the "Instant sandbox" is recommended.

![Signup](https://github.com/OfficeDev/TeamsAppCamp1/blob/main/Labs/Assets/01-004-JoinM365DevProgram2.png?raw=true)

Follow the wizard and select your administrator username and password, tenant domain name, etc. The domain name you choose is just the left-most portion - for example if you enter "Contoso" your domain will be "Contoso.onmicrosoft.com".

Remember this information as you'll need it throughout the labs! You will log in as <username>@<domain>.onmicrosoft.com with the password your chose. You'll be prompted for your phone number and then the system will set up your subscription.

Eventually you'll be prompted to log into your new tenant. Be sure to use the new administrator credentials you just created, not the ones you used when you signed up for the developer program.

---
😎 DON'T DEVELOP IN PRODUCTION: It may be tempting to build solutions right where you work every day, but there are good reasons to have a dedicated dev tenant - and probably additional staging/test tenants. They're free, and you can safely experiment as a tenant admin without risking your production work. 

---
😎 NAVIGATING MANY TENANTS: Consider creating a browser profile for each tenant that will have its own favorites, stored credentials, and cookies so you can easily switch between tenants as you work.

---
😎 CHANGES ROLL OUT FIRST TO "TARGETED RELEASE" TENANTS. You may want to [enable Targeted Release](https://docs.microsoft.com/microsoft-365/admin/manage/release-options-in-office-365) in your developer tenant and keep production on Standard Release so you have a head start to test out new features.

---

- Enable Teams application uploads

By default, end users can't upload Teams applications directly; instead an administrator needs to upload them into the enterprise app catalog. In this step you will enable direct uploads to make development easier and allow installation directly from the Teams user interface.

  a. In the left panel of the admin center, click "Show all" to open up the entire navigation

  ![M365 Admin](https://github.com/OfficeDev/TeamsAppCamp1/blob/main/Labs/Assets/01-005-M365Admin.png?raw=true)

  When the panel opens, click Teams to open the Microsoft Teams admin center.

  ![M365 Admin](https://github.com/OfficeDev/TeamsAppCamp1/blob/main/Labs/Assets/01-006-M365Admin2.png?raw=true)

  b. In the left of the Microsoft Teams admin center, open the Teams apps accordion 1️⃣ and select Setup Policies 2️⃣. You will see a list of App setup policies. Click the Global (Org-wide default) policy 3️⃣.

  ![Teams admin](https://github.com/OfficeDev/TeamsAppCamp1/blob/main/Labs/Assets/01-007-TeamsAdmin1.png?raw=true)

 c. Ensure the first switch, "Upload custom apps" is turned On. And select **Save** button at the end of this page.

 ![Teams admin](https://github.com/OfficeDev/TeamsAppCamp1/blob/main/Labs/Assets/01-008-TeamsAdmin2.png?raw=true)

 We have been working to get this enabled by default on developer tenants, so it may already be set for you. The change can take up to 24 hours to take effect, but usually it's much faster.

 If you intend to do [Lab A08](https://github.com/OfficeDev/TeamsAppCamp1/blob/main/Labs/Labs-A/Lab-A08.md) or [Lab B08](https://github.com/OfficeDev/TeamsAppCamp1/blob/main/Labs/Labs-B/Lab-B08.md)
---

To complete lab 8 for licensing and monetization, you will also need: 

- [PowerShell 7](https://github.com/PowerShell/PowerShell/releases/tag/v7.2.1)
- Install the following PowerShell modules:
  - [Microsoft Graph PowerShell SDK](https://github.com/microsoftgraph/msgraph-sdk-powershell#powershell-gallery)

      ``` command
      Install-Module Microsoft.Graph -AllowClobber -Force
      ```

  - [Azure Az PowerShell module](https://docs.microsoft.com/en-us/powershell/azure/install-az-ps?view=azps-6.4.0#installation)

      ``` command
      Install-Module -Name Az -Scope CurrentUser -Repository PSGallery -AllowClobber -Force 
      ```
  
- [.NET Core 3.1 SDK](https://dotnet.microsoft.com/download/dotnet/3.1)

OPTIONAL: If you want to run these applications locally or modify them, you may find these tools helpful:

- [Visual Studio 2019](https://visualstudio.microsoft.com/vs/)
   >**Note:** use **Visual Studio Installer** to install the following development toolsets:
  - ASP.NET and web development
  - Azure development
  - Office/SharePoint development
  - .NET cross-platform development

- Install [.NET Framework 4.8 Developer Pack](https://dotnet.microsoft.com/download/dotnet-framework/thank-you/net48-developer-pack-offline-installer)
