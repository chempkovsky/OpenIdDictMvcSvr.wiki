### Ready to use project
1. Go to [OidcStarterMvcClient](https://github.com/chempkovsky/OpenIdDictMvcSvr/tree/master/OidcStarterMvcClient) for ready to use project.

### Steps to create the starte app
1. Create `Asp.Net Core Web app` with `Authentification type = none`
2. Add [Controller/AccountController.cs](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/OidcStarterMvcClient/Controllers/AccountController.cs) to the project.
3. Add the following code to [Pages/Shared/_Layout.cshtml](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/OidcStarterMvcClient/Pages/Shared/_Layout.cshtml) file:
````
                    @* begin Oidc added lines *@
                    <ul class="navbar-nav">
                        @if ((User.Identity == null) || (!(User.Identity.IsAuthenticated)))
                        {
                            <li class="nav-item">
                                <a class="nav-link text-dark" asp-controller="Account" asp-action="Login">Login</a>
                            </li>
                        }
                        else
                        {
                            <li class="nav-item">
                                <a class="nav-link text-dark" asp-controller="Account" asp-action="Logout">Logout</a>
                            </li>
                        }
                    </ul>
                    @* end Oidc added lines *@

````
4. Modify [Program.cs](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/OidcStarterMvcClient/Program.cs)

**Note:** All added code is surrounded by comments:
````
#region begin Oidc added lines
...
#endregion
````

5. Modify user `s3@gmail.com`

````json
"Users": [
...
    {
      "Email": "s3@gmail.com",
      "Password": "Qwerty123$",
      "UserRoles": [],
      "UserGroups": [],
      "UserScopes": [
        {
          "OidcAppName": "OidcMvcClient",
          "OidcScopes": "openid email profile subject roles offline_access GetCalimsScp GetRedirScp",
          "OidcAudiences": "OidcWebApiResource OidcWebApiIntrospectionResource"
        },
        {
          "OidcAppName": "OidcStarterMvcClient",
          "OidcScopes": "openid email profile subject roles offline_access GetCalimsScp GetRedirScp",
          "OidcAudiences": "OidcWebApiResource OidcWebApiIntrospectionResource"
        }
      ]
    }
...
]
````

6. Add `OidcStarterMvcClient`-app to the server

````json
"Applications": [
...
    {
      "ClientId": "OidcStarterMvcClient",
      "ClientSecret": "OidcStarterMvcClient_secrete",
      "DisplayName": "DisplayName for OidcStarterMvcClient",
      "ConsentType": "explicit",
      "ClientType": "confidential",
      "Requirements": [ "ft:pkce" ],
      "RedirectUris": [ "https://localhost:7060/signin-oidc" ],
      "PostLogoutRedirectUris": [ "https://localhost:7060/signout-callback-oidc" ],
      "Permissions": [ "ept:authorization", "ept:introspection", "ept:logout", "ept:token", "gt:authorization_code", "gt:refresh_token", "rst:code", "scp:email", "scp:profile", "scp:roles", "scp:openid", "scp:subject", "scp:offline_access", "scp:GetCalimsScp", "scp:GetRedirScp" ],
      "DisplayNames": [
        {
          "Key": "ru-Ru",
          "Value": "Имя для OidcStarterMvcClient"
        },
        {
          "Key": "en-US",
          "Value": "DisplayName for OidcStarterMvcClient"
        }
      ]
    }
...
]
````
