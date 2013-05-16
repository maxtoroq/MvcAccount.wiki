## Registration
Using [MvcCodeRouting](http://mvccoderouting.codeplex.com/) you can register MvcAccount like this:

```csharp
using MvcCodeRouting;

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

The `baseRoute` parameter can be anything you want.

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
