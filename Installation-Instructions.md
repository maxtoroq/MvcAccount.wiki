## Registration
Using [MvcCodeRouting](http://mvccoderouting.codeplex.com/) you can register MvcAccount like this:

```csharp
using System;
using System.Web.Routing;
using System.Web.Mvc;
using MvcCodeRouting;

void Application_Start() {
   RegisterRoutes(RouteTable.Routes);
   RegisterViewEngines(ViewEngines.Engines);
}

void RegisterRoutes(RouteCollection routes) {

   routes.MapCodeRoutes(
      baseRoute: "Account",
      rootController: typeof(MvcAccount.Web.AccountController),
      settings: new CodeRoutingSettings {
         EnableEmbeddedViews = true,
         Configuration = new MvcAccount.AccountConfiguration {
            // set configuration properties
         }
      }
   );
}

void RegisterViewEngines(ViewEngineCollection engines) {
   engines.EnableCodeRouting();
}
```

The `baseRoute` parameter can be anything you want, adjust the `loginUrl` accordingly:

```xml
<system.web>
   <authentication mode="Forms">
      <forms loginUrl="~/Account/SignIn" />
   </authentication>
</system.web>
```

## Dependencies
Before you can start using MvcAccount you must provide its dependencies. There are three ways to do this, you can use constructor injection for MvcAccount's controllers, you can set various resolver settings on [AccountConfiguration](http://maxtoroq.users.sourceforge.net/mvcaccount/library/?topic=html/Properties_T_MvcAccount_AccountConfiguration.htm) for each dependency, or you can just set [AccountConfiguration.DependencyResolver](http://maxtoroq.users.sourceforge.net/mvcaccount/library/?topic=html/P_MvcAccount_AccountConfiguration_DependencyResolver.htm).

### Option 1: Constructor injection for MvcAccount's controllers
If you are not familiar with dependency injection see Option 2.

### Option 2: Set the various resolver settings for each dependency
This option is the easiest one to setup.

```csharp
routes.MapCodeRoutes(
   // ... code omitted for clarity
   settings: new CodeRoutingSettings {
      Configuration = new MvcAccount.AccountConfiguration {
         AccountRepositoryResolver = () => new MyAccountRepository(),
         PasswordServiceResolver => () => new MvcAccount.Web.Security.SqlMembershipProviderPasswordService(MembershipPasswordFormat.Hashed)
      }
   }
);
```

### Option 3: Set AccountConfiguration.DependencyResolver
Use this one if you are already using a dependency injection container.

```csharp
routes.MapCodeRoutes(
   // ... code omitted for clarity
   settings: new CodeRoutingSettings {
      Configuration = new MvcAccount.AccountConfiguration {
         DependencyResolver = (type) => MyContainer.Resolve(type)
      }
   }
);
```

### MvcAccount.AccountRepository
Responsible for querying account information and persisting changes. The Find methods must return an instance of a public class with the following public properties:

| Name	                             | Type
| ---------------------------------- | -------------------
| Disabled	                     | Boolean
| Email	                             | String
| EmailChangeTicketExpiration	     | Nullable&lt;DateTime>
| EmailVerificationTicketExpiration  | Nullable&lt;DateTime>
| EmailVerified	                     | Boolean
| FailedSignInAttempts	             | Int32
| FailedSignInAttemptWindowStart     | Nullable&lt;DateTime>
| Id                                 | Any type is allowed
| LastSignIn                         | Nullable&lt;DateTime>
| Password                           | String
| PasswordResetTicketExpiration      | Nullable&lt;DateTime>
| Username                           | String

### MvcAccount.PasswordService
Responsible for encrypting and comparing passwords. MvcAccount includes two implementations you can choose from:

- [ClearTextPasswordService](http://maxtoroq.users.sourceforge.net/mvcaccount/library/?topic=html/T_MvcAccount_ClearTextPasswordService.htm): Use if passwords are stored in clear text.
* [SqlMembershipProviderPasswordService](http://maxtoroq.users.sourceforge.net/mvcaccount/library/?topic=html/T_MvcAccount_Web_Security_SqlMembershipProviderPasswordService.htm): Provides SHA1 and MachineKey-based encryption, as implemented by [SqlMembershipProvider](http://msdn.microsoft.com/library/system.web.security.sqlmembershipprovider).

## Layout
MvcAccount does not include a layout, you have to provide it. Most views require a `head` section to render the page `<title>`.

```xml
<!DOCTYPE html>
<html>
<head>
    @RenderSection("head", required: false)
</head>
<body>
    @RenderBody()
</body>
</html>
```

# SMTP
You need to [configure an SMTP server](http://msdn.microsoft.com/library/w355a94k) so MvcAccount can send notification and verification emails:

```xml
<system.net>
   <mailSettings>
      <smtp from="noreply@example.com">
         <network 
            host="mail.example.com" 
            userName="noreply@example.com" 
            password="ThisIsNotARealPassword"/>
      </smtp>
   </mailSettings>
</system.net>
```

## Languages
MvcAccount is fully localized in several languages. The easiest way to view the pages using the preferred language setting of the user's browser is to set `uiCulture="auto"` in Web.config:

```xml
<system.web>
   <globalization uiCulture="auto" />
</system.web>
```

English (en) is the fallback language.

## Custom error pages and status codes
MvcAccount uses various 4xx status codes when an operation cannot be completed, while at the same time returning a view with a description of the error and possibly a form to retry the request. To prevent custom error pages from replacing the original response you need to set `existingResponse="PassThrough"` in Web.config:

```xml
<system.webServer>
   <httpErrors existingResponse="PassThrough" />
</system.webServer>
```

### Next: [Customization →](Customization)