### Reading
- The road map was described in the [Getting started](https://documentation.openiddict.com/guides/getting-started.html)-article.
- But instead of the recommended [samples](https://github.com/openiddict/openiddict-samples/tree/dev/samples) the starting code was cloned from the  [sandbox](https://github.com/openiddict/openiddict-core/tree/dev/sandbox/OpenIddict.Sandbox.AspNetCore.Server).
- The following projects were studied as well 
  - [OrchardCore.OpenId](https://github.com/openiddict/openiddict-core/tree/dev/sandbox/OpenIddict.Sandbox.AspNetCore.Server)
  - [openiddict-ui](https://github.com/thomasduft/openiddict-ui)
  - [pixel-identity](https://github.com/Nfactor26/pixel-identity)
  - [Abp starter app](https://abp.io/get-started) 
- [Scaffold Identity in ASP.NET Core projects](https://learn.microsoft.com/en-US/aspnet/core/security/authentication/scaffold-identity?view=aspnetcore-7.0&tabs=visual-studio)
- To localize the application, we followed the recommendations of the article: [Make an ASP.NET Core app's content localizable](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization/make-content-localizable?view=aspnetcore-7.0)
- [Enable QR code generation for TOTP authenticator apps in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/identity-enable-qrcodes?view=aspnetcore-7.0)
- [QRCode.js](https://github.com/davidshimjs/qrcodejs#qrcodejs)
- [Basic Usages of QRCode.js](https://davidshimjs.github.io/qrcodejs/)

### Creation steps
1. Using `Asp.Net Web App` template we created a new project with `Authentification type`=`Individual Account`
2. In the Solution Explorer of the Visual Studio we right-clicked the project node and selected `Add/New Scaffolded Item`. 
Next choosen `Identity` and clicked `Add`-button. In the `Add Identity` dialog box, checked all the boxes, defined DbContext class and clicked `Add`-button. 
3. A separate localizer class along with `.ru.resx`-file was created for each Razor page. A separate `.ru.resx`-file was created for each InputModel class of the Razor pages.
4. `.csproj`-file was updated to reference the latest OpenIddict packages:
````xml
<PackageReference Include="OpenIddict.AspNetCore" Version="4.8.0" />
<PackageReference Include="OpenIddict.EntityFrameworkCore" Version="4.8.0" />
````
5. [AuthorizationController.cs](https://github.com/openiddict/openiddict-core/blob/dev/sandbox/OpenIddict.Sandbox.AspNetCore.Server/Controllers/AuthorizationController.cs) of the [sanbox](https://github.com/openiddict/openiddict-core/tree/dev/sandbox/OpenIddict.Sandbox.AspNetCore.Server) was the source for [OpenIddictController.cs](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/OpenIdDictMvcLib/Controllers/OpenIddictController.cs)-file
6. [Startup.cs](https://github.com/openiddict/openiddict-core/blob/dev/sandbox/OpenIddict.Sandbox.AspNetCore.Server/Startup.cs) was the source for the [Program.cs](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/OpenIdDictMvcSvr/Program.cs)
7. [UserinfoController.cs](https://github.com/openiddict/openiddict-core/blob/dev/sandbox/OpenIddict.Sandbox.AspNetCore.Server/Controllers/UserinfoController.cs) was a source for [OidcUserinfoController.cs](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/OpenIdDictMvcLib/Controllers/OidcUserinfoController.cs)
8. [OidcGroup](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/OpenIdDictMvcContext/Data/OidcGroup.cs)-entity was added to the project
9. [OidcGroupScope](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/OpenIdDictMvcContext/Data/OidcGroupScope.cs)-entity was added to the project
10. [OidcScope](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/OpenIdDictMvcContext/Data/OidcScope.cs)-entity was added to the project
11. [OidcUserScope](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/OpenIdDictMvcContext/Data/OidcUserScope.cs)-entity was added to the project
12. Using [Create controller and views](https://learn.microsoft.com/en-us/aspnet/mvc/overview/getting-started/getting-started-with-ef-using-mvc/creating-an-entity-framework-data-model-for-an-asp-net-mvc-application#create-controller-and-views), Mvc controllers and Views for almost all project entities were created.
13. The task of filling the project database with initial data  (two roles and admin user) forced us to create [OpenIdDictDbMigrator](https://github.com/chempkovsky/OpenIdDictMvcSvr/tree/master/OpenIdDictDbMigrator) utility. (We have abandoned the use of Worker class for seeding).
14. To create the utility, we had to split the original project into subprojects.

- **Note:** By comparing the cloned sandbox files with the server project files, it is easy to detect all modifications of the original source.

### OpenIdDict clients app
We did not use the OpenIdDict client library. Instead, the `Microsoft.AspNetCore.Authentication.OpenIdConnect` library was used for Mvc client app and `Microsoft.AspNetCore.Authentication.JwtBearer` library was used for WebApi resource servers.

### User scopes for app and User groups for app
OpenIdDict supports roles. In [bad news about a single access token](https://github.com/chempkovsky/OpenIdDictMvcSvr/wiki/001%E2%80%90QUICKSTARTS#bad-news-about-a-single-access-token-for-requesting-data-from-many-resource-servers) paragraph we showed that this is not enough. Reading `Azure AD with Openid Connect` and `Auth0` docs led us to the conclusion that introducing `user scopes` and `users groups` is not such a bad idea. It is easy to understand, easy to implement and easy to maintain. As they say, "keep it simple". Again, we're talking about a client application and a pair of resource servers that don't trust each other but trust the client application. In the case of SPA and the same scope names for different resource servers it is impossible (we think) to implement a secure solution unless the OpenID Connect protocol is somehow extended. Relying on any additional security implementation on the client side is a completely bad idea. From our point of view, implementing some additional OpenId connection server function should ensure that a given client application with a given user behaves as expected without surprises.