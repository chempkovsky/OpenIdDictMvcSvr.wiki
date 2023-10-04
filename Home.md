Welcome to the OpenIdDictMvcSvr wiki!

## OpenIdDictMvcSvr

OpenIdDictMvcSvr is a Mvc based UI on top of https://github.com/openiddict/openiddict-core and Asp.Net Core Identity with an aim to quickly setup an OpenID Connect service for your applications. OpenIdDictMvcSvr provides a web based UI to manage Users Roles and Claims associated with Asp.Net Core Identity as well as entities like OpenIddictApplicationDescriptor, OpenIddictScopeDescriptor, OpenIddictEntityFrameworkCoreToken and OpenIddictEntityFrameworkCoreAuthorization required by https://github.com/openiddict/openiddict-core.
In addition, the following categories are introduced: user group, application scopes for a group, application scopes for a user, as well as the implementation of such categories.<br/>
Scoped user groups allow you to limit the list of scopes and audiences for the current user and the current application. This feature can be enabled or disabled globally using the appsettings.json file.<br/>
If this feature is enabled, the end user after `login` will receive an empty list of scopes and audiences until that user is assigned to a group that has a triple (application, scopes, audiences) or until the triple (application, scopes, audiences) will not be assigned directly to the user.

## Features
* Support for multiple databases such as Sqlite(for testing), MySql, Postgres SQL and Microsoft SQL Server.
* MVC based UI to easily manage users, roles, user claims, role claims, applications, scopes, authorization, tokens, user groups, application scopes for group, application scopes for user.
* Host inside docker or standalone on windows/linux
* Includes a console application to quickly populate the database with data.


