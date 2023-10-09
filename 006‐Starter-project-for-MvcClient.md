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
