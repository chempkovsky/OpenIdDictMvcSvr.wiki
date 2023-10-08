### Overview
The quickstart provides step by step instructions for getting the solution ready testing and code modification. This will help you feel comfortable with the projects and understand if you really need this code. From our point of view, this project is useful as an introduction to the OpenId Connect philosophy. We'll look at some of the security issues associated with Open Id Connect in a moment. In the meantime, let's prepare the projects for launch.

### Reading
1. [Architectural considerations for identity in a multitenant solution](https://learn.microsoft.com/en-us/aspnet/core/security/identity-management-solutions?view=aspnetcore-7.0). The most important note:
> "Building your own IdP is complex, expensive, and difficult to build securely. Building your own identity provider is [an antipattern](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/approaches/identity#building-or-running-your-own-identity-system). We don't recommend it."
2. [Identity management solutions for .NET web apps](https://learn.microsoft.com/en-us/aspnet/core/security/identity-management-solutions?view=aspnetcore-7.0)
3. [OpenIddict](https://documentation.openiddict.com/index.html)
4. [Pixel Identity](https://github.com/Nfactor26/pixel-identity#pixel-identity)
5. [OrchardCore.OpenId](https://docs.orchardcore.net/fr/latest/docs/reference/modules/OpenId/)
6. [ABP OpenIddict Module](https://docs.abp.io/en/abp/latest/Modules/OpenIddict)
7. [OpenIddict UI](https://github.com/thomasduft/openiddict-ui#openiddict-ui)
8. [IdentityServer4](https://identityserver4.readthedocs.io/en/latest/index.html)
9. [Duende IdentityServer](https://docs.duendesoftware.com/identityserver/v6/overview/)

### Quickstart Steps
#### Install Visual Studio 2022 Community Edition.
Go to page [Community](https://visualstudio.microsoft.com/vs/community) and follow the instructions

#### Clone the Repo
1. Go to [Start page](https://github.com/chempkovsky/OpenIdDictMvcSvr)
2. Click the "Code"-button
3. Click the "Copy"-button
<details>
  <summary>Click to show the picture</summary>

![001CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/001CloneRepo.png)
</details>

4. Create an empty folder on your local disk

    - Launch `cmd.exe`
    - Run the following commands
<details>
  <summary>Click to show the commands</summary>

```
c:
cd c:\
mkdir OpenIdDictMvcSvr
```
</details>

5. Launch Visual Studio 2022

    - On the Welcome-dialog click "Clone a repository"-button. It will show "Clone Repository"-dialog

<details>
  <summary>Click to show the picture</summary>

![002CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/002CloneRepo.png)

</details>

6. On the "Clone Repository"-dialog 
    - paste from the clipboard (Step 3) into "Repository location"-input box
    - type `c:\OpenIdDictMvcSvr` into "Path"-input box
    - Click "Clone"-button

<details>
  <summary>Click to show the picture</summary>

![003CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/003CloneRepo.png)

</details>

#### Determining the path to your TEMP folder
You will use `OpenIdDictDbMigrator`-console app to determine the path of your `TEMP`-folder

7. In the solution explorer of the Visual studio
    - Right click `OpenIdDictDbMigrator`-project and choose `Debug/Start new instance`-menu item
    - `OpenIdDictDbMigrator`-console application will be launched
<details>
  <summary>Click to show the picture</summary>

![005CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/005CloneRepo.png)

</details>

8. `OpenIdDictDbMigrator` prints the path of your `TEMP`-folder
    - Copy the folder
    - Click `n`
    - Close the program window

<details>
  <summary>Click to show the picture</summary>

![004CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/004CloneRepo.png)

</details>

#### Modify appsettings.json of the `OpenIdDictDbMigrator`-project
Let's assume the folder name you copied in step 8 looks like this:
```
C:\Users\yury.RUPBES\AppData\Local\Temp\
```
9. Add to the end of the line the file name you like. For instance `OpenIdDictMvcTestSvr.sqlite3`. At the beginning of the line type `Filename=`. So the resulting path will be as follows
```
Filename=C:\Users\yury.RUPBES\AppData\Local\Temp\OpenIdDictMvcTestSvr.sqlite3
```
10. Open the `appsettings.json`-file of the OpenIdDictDbMigrator project in the visual studio editor.
11. Update the `ConnectionStrings:DefaultConnection`-section to include the string you created in step 9. Set `UseMsSql` to `false`.  So the result will be as follows
<details>
  <summary>Click to show the code</summary>

````json
{
  "UseMsSql": false,

  "ConnectionStrings": {
    "DefaultConnection": "Filename=C:\\Users\\yury.RUPBES\\AppData\\Local\\Temp\\OpenIdDictMvcTestSvr.sqlite3",
     ...
  },
  "Scopes": [
   ...
  ]
  ...
}

```` 
</details>
12. Save the `appsettings.json`-file.

#### Launch OpenIdDictDbMigrator-console application the second time
13. Please repeat the `step 7` to start OpenIdDictDbMigrator-console application
14. Answer `y` until the end of the program. It will create a database file for SQLITE and populate the database with data that we will use later. Those, it will prepare the OpenIdDict server to start.
    - **Note:** All the data for Insert operation it takes from the `appsettings.json`-file.

#### Modify appsettings.json of the OpenIdDictMvcSvr-project
15. Open the `appsettings.json`-file of the OpenIdDictMvcSvr project in the visual studio editor.
16. Update the `ConnectionStrings:DefaultConnection`-section to include the string you created in step 9. Set `UseMsSql` to `false`.  So the result will be as follows
<details>
  <summary>Click to show the code</summary>

````json
{
  "UseMsSql": false,

  "ConnectionStrings": {
    "DefaultConnection": "Filename=C:\\Users\\yury.RUPBES\\AppData\\Local\\Temp\\OpenIdDictMvcTestSvr.sqlite3",
     ...
  },
  ...
}

```` 
</details>

17. Modify `Oidc`-section as follows

<details>
  <summary>Click to show the code</summary>


````json
{
  "UseMsSql": false,

  "ConnectionStrings": {
    "DefaultConnection": "Filename=C:\\Users\\yury.RUPBES\\AppData\\Local\\Temp\\OpenIdDictMvcTestSvr.sqlite3",
     ...
  },
  ...
  "Oidc": {
    "UseReferenceTokens": {
      "RefreshTokens": false,
      "AccessTokens": false
    },
    "TokenEncryption": {
      "DisableAccessTokenEncryption": true
    },
    "TokenLifetime": {
      "AccessTokenLifetimeFromMinutes": 20,
      "IdentityTokenLifetimeFromMinutes": 20,
      "RefreshTokenLifetimeFromMinutes": 240
    }
  },
  ...
}

```` 
</details>

18. Save the `appsettings.json`-file.

#### Launche OpenIdDictMvcSvr, OidcWebApiResource, OidcWebApiIntrospectionResource, OidcMvcClient
19. Please repeat the step 7 to start OpenIdDictMvcSvr-application. Do not stop it.
20. Please repeat the step 7 to start OidcWebApiResource-application. Do not stop it.
21. Please repeat the step 7 to start OidcWebApiIntrospectionResource-application. Do not stop it.
22. Please repeat the step 7 to start OidcMvcClient-application. Do not stop it.

#### Login OidcMvcClient as `s3@gmail.com/Qwerty123$`
23. Switch to the **OidcMvcClient browser** window and click login.
<details>
  <summary>Click to show the picture</summary>

![006CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/006CloneRepo.png)

</details>

24. Type Email=`s3@gmail.com` and Password=`Qwerty123$` and click login.

<details>
  <summary>Click to show the picture</summary>

![007CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/007CloneRepo.png)

</details>


25. On the next page click "Yes".

<details>
  <summary>Click to show the picture</summary>

![008CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/0083CloneRepo.png)

</details>

26. Calling Web Api Services
    - Click `Make external WebApi method call`-button and `Make external Introspection WebApi method call` and make sure the responces are the list of claims.

<details>
  <summary>Click to show the picture</summary>

![0083CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/010CloneRepo.png)

</details>

27. Logout

#### Login OidcMvcClient as `s1@gmail.com/Qwerty123$`
Repeat steps 23 to 27 and make sure that clicking the `Make an external method call to Introspection Web Api` button returns `Unauthorized` result.
````
Unauthorized:Unauthorized
````
Take a look at the Scope resource available to the user.
<details>
  <summary>Click to show the picture</summary>

![0081CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/0081CloneRepo.png)

</details>


#### Login OidcMvcClient as `s2@gmail.com/Qwerty123$`
Repeat steps 23 to 27 and make sure that clicking the `Make external WebApi method call` button returns `Unauthorized` result.
````
Unauthorized:Unauthorized
````

Take a look at the Scope resource available to the user.
<details>
  <summary>Click to show the picture</summary>

![0082CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/0082CloneRepo.png)

</details>


#### Access token, Id token and Refresh Token
Login as `s2@gmail.com/Qwerty123$` and make sure that **Access token**, **Id token** and **Refresh Token** are large strings containing a period.

<details>
  <summary>Click to show the picture</summary>

![0011CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/011CloneRepo.png)

</details>

#### Request and Response Scopes
As you may have noticed, the current implementation of the **Authorization Server** may return fewer scopes and associated resources than the client requests. We need to answer whether this is correct from a standards point of view.

Please take a look at the article 2.1. of the [OpenID Connect Standard 1.0 - draft 16](https://openid.net/specs/openid-connect-standard-1_0-16.html). 
They say 
> 2.1.  OpenID Connect Scope Values <br/>
...The Authorization Server **MAY fully or partially ignore** the scope values requested by the Client based on the Authorization Server policy or the End-User's instructions. A Client may elect to only request a subset of the information available from the UserInfo Endpoint...

#### Access many Resource servers with One Access token.
We haven't examined the **Oidcmvcclient** source code yet, but it looks like it is using the same data access token for different resource servers.

Indeed, please compare the code for both handlers.

<details>
  <summary>Click to show the code</summary>

````csharp
        public async Task OnPostWebApiMakecall()
        {
            using var httpClient = new HttpClient();
            httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
            var accessToken = await HttpContext.GetTokenAsync("access_token") ?? "";
            httpClient.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", accessToken);

            using HttpResponseMessage resp = await httpClient.GetAsync("https://localhost:7298/Claims/GetCalims");
            if (resp.IsSuccessStatusCode) 
            {
                ResourceCallResult = resp.StatusCode + ":" + await resp.Content.ReadAsStringAsync();
            }
            else
            {
                ResourceCallResult = resp.StatusCode + ":" + resp.ReasonPhrase ?? "ReasonPhrase is empty";
            }
            ResourceCallResult = ResourceCallResult.Replace("},{", "},\n{");
        }

        public async Task OnPostWebApiIntrospectionMakecall()
        {
            using var httpClient = new HttpClient();
            httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
            var accessToken = await HttpContext.GetTokenAsync("access_token") ?? "";
            httpClient.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", accessToken);
            using HttpResponseMessage resp = await httpClient.GetAsync("https://localhost:7148/Claims/GetCalims");
            if (resp.IsSuccessStatusCode) 
            {
                IntrospectionResourceCallResult = resp.StatusCode + ":" + await resp.Content.ReadAsStringAsync();
            }
            else
            {
                IntrospectionResourceCallResult = resp.StatusCode + ":" + resp.ReasonPhrase ?? "ReasonPhrase is empty";
            }
            IntrospectionResourceCallResult = IntrospectionResourceCallResult.Replace("},{", "},\n{");
        }
````
</details>


#### Bad news about a single access token for requesting data from many resource servers.
Please read [16.8.  Access Token Redirect](https://openid.net/specs/openid-connect-core-1_0.html) paragraph first.

28. Please start OpenIdDictMvcSvr, OidcWebApiResource, OidcWebApiIntrospectionResource, OidcMvcClient as described above
29. Please login into OpenIdDictMvcSvr as `s3@gmail.com/Qwerty123$` as described above
30. Click `Make external WebApi Redir method call`-button
31. Click `Make external Introspection WebApi Redir method call`-button

In both cases we obtained the correct data.<br/>
Let's examine the code of the resource server controllers. One resource server calls the method of another resource server and uses "access_token" received from the client app. 

**Such a scenario is acceptable if and only if both resource server trusts to each other!!!!** Suppose, resource servers belong to different concurrent companies and the server of one one company may steals data from the server of another company using access token of the third company. Let's say the two companies that own resource servers trust the company that owns client application, but do not trust each other. Let's assume that the company that owns the client application has promised not to transfer data from the resource servers to anyone!!!

<details>
  <summary>Click to show the code</summary>

````csharp
        [HttpGet]
        [Route("[controller]/GetRedirCalims")]
        [Authorize(Policy = "HasGetRedirScope")]
        public async Task<string> GetRedirCalims()
        {
            using var httpClient = new HttpClient();
            httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
            var accessToken = await HttpContext.GetTokenAsync("access_token") ?? "";
            httpClient.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", accessToken);
            using HttpResponseMessage resp = await httpClient.GetAsync("https://localhost:7298/Claims/GetCalims");
            if (resp.IsSuccessStatusCode) 
            {
                return resp.StatusCode + ":" + await resp.Content.ReadAsStringAsync();
            }
            else
            {
                return resp.StatusCode + ":" + resp.ReasonPhrase ?? "ReasonPhrase is empty";
            }
        }
````
</details>

Adding to the written above, let us reference [3. Security Considerations](https://datatracker.ietf.org/doc/html/rfc8707#name-security-considerations) article of the [RFC8707](https://tools.ietf.org/html/rfc8707) document.

>An audience-restricted access token that is legitimately presented to a resource cannot then be taken by that resource and presented elsewhere for illegitimate access to other resources. The resource parameter enables a client to indicate the protected resources where the requested access token will be used, which in turn enables the authorization server to apply the appropriate audience restrictions to the token.

Talking about common strategy, from the OpenId Connect server's perspective, we cannot rely on the list of resources sent by the client app. The client can send the list of the audiences. The common strategy must guarantee that access token will have `aud` populated with only one item. We will return to that later.

<details>
  <summary>Click to show the code</summary>

````csharp
    .AddOpenIdConnect(OpenIdConnectDefaults.AuthenticationScheme, o =>
    {
     ...
        o.Events.OnRedirectToIdentityProvider = cntxt =>
        {
            cntxt.ProtocolMessage.SetParameter("audience", "resource1;resource2;resource3 resource4 resource5    resourceN");
            return Task.CompletedTask;
        };
     ...
    }
````
</details>


#### RefreshTokens AccessTokens references
32. Modify `appsettings.json`-file of OpenIdDictMvcSvr-project by changing `"UseReferenceTokens": {"RefreshTokens": true , "AccessTokens": true}`

<details>
  <summary>Click to show the code</summary>


````json
{
  "UseMsSql": false,

  "ConnectionStrings": {
    "DefaultConnection": "Filename=C:\\Users\\yury.RUPBES\\AppData\\Local\\Temp\\OpenIdDictMvcTestSvr.sqlite3",
     ...
  },
  ...
  "Oidc": {
    "UseReferenceTokens": {
      "RefreshTokens": true,
      "AccessTokens": true
    },
    "TokenEncryption": {
      "DisableAccessTokenEncryption": true
    },
    "TokenLifetime": {
      "AccessTokenLifetimeFromMinutes": 20,
      "IdentityTokenLifetimeFromMinutes": 20,
      "RefreshTokenLifetimeFromMinutes": 240
    }
  },
  ...
}

```` 
</details>


33. Start OpenIdDictMvcSvr, OidcWebApiResource, OidcWebApiIntrospectionResource, OidcMvcClient as described above
34. Login into OpenIdDictMvcSvr as `s3@gmail.com/Qwerty123$` as described above
35. Make sure that asccess toke and refresh token become very short strings.
````
hbBCtmWDXJHF_jzQQsaeFEPQXLGaVVDLE2P9wHUduwY
````
and
````
umWCULemsUEP-kxG5bsbgFq8SGd6aj7ULqd15CwkPTs
````

36. Click `Make external WebApi method call`-button
make shure that the respoce is `Unauthorized:Unauthorized`
37. Click `Make Introspection external WebApi method call`-button
make shure that the respoce is a list of the claim
38. Compare `authentification` settings of the resource servers. 


<details>
  <summary>Click to show the code</summary>

For OidcWebApiResource server:

````csharp
#region authentification
builder.Services.AddAuthentication(options => {
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultScheme = JwtBearerDefaults.AuthenticationScheme;
}).AddJwtBearer(JwtBearerDefaults.AuthenticationScheme, o => {
    o.SaveToken = true;
    o.Authority = "https://localhost:7067/";
    o.Audience = "OidcWebApiResource";
    o.ConfigurationManager = new ConfigurationManager<OpenIdConnectConfiguration>(
                                    "https://localhost:7067/.well-known/openid-configuration",
                                    new OpenIdConnectConfigurationRetriever(),
                                    new HttpDocumentRetriever());


    // o.MetadataAddress = "https://localhost:7067/.well-known/openid-configuration";

    o.TokenValidationParameters.ValidateIssuer = true;
    o.TokenValidationParameters.ValidateAudience = true; // <<<<<----- !!!!!!
    o.TokenValidationParameters.ValidateLifetime = true;
    o.TokenValidationParameters.ValidateTokenReplay = true;

    // o.TokenValidationParameters.TokenDecryptionKey = new SymmetricSecurityKey(Convert.FromBase64String("HKWKHaGFRyiUfgqKdAHOefFqzs44/U26bKPOw3Lk9yY="));
    
    o.TokenValidationParameters.ValidAudience = "OidcWebApiResource";
    o.TokenValidationParameters.RequireSignedTokens = true;
//    o.TokenValidationParameters.IssuerSigningKeys = signingKeys;
    o.TokenValidationParameters.IssuerSigningKey = null;
    o.TokenValidationParameters.ValidateIssuerSigningKey = true;

    if (o.Events == null) o.Events = new JwtBearerEvents();
    o.Events.OnTokenValidated = cntxt =>
    {
        if (cntxt.Principal != null)
        {
            if (cntxt.Principal.Claims != null)
            {
                var scp = cntxt.Principal.Claims.Where(c => c.Type == "scope").FirstOrDefault();
                if ((scp != null) && (!string.IsNullOrEmpty(scp.Value)))
                {
                    var scopes = scp.Value.Split(' ');
                    if (scopes != null && (cntxt.Principal != null) && cntxt.Principal.Identity is ClaimsIdentity identity)
                    {
                        foreach (var scope in scopes)
                        {
                            identity.AddClaim(new Claim("scope", scope));
                        }
                    }
                }
            }
        }


        return Task.CompletedTask;
    };
    o.Events.OnMessageReceived = cntxt =>
    {
        return Task.CompletedTask;
    };
    o.Events.OnAuthenticationFailed = cntxt =>
    {
        return Task.CompletedTask;
    };
});
builder.Services.AddHttpContextAccessor();
#endregion

````

For OidcWebApiIntrospectionResource server:

````csharp
#region authentification
builder.Services.AddAuthentication(options => {
    options.DefaultScheme = JwtBearerDefaults.AuthenticationScheme;
})
.AddOAuth2Introspection(OAuth2IntrospectionDefaults.AuthenticationScheme, o => {
    o.Authority = "https://localhost:7067/";
    o.ClientId = "OidcWebApiIntrospectionResource";
    o.ClientSecret = "OidcWebApiIntrospectionResource_secret";
    //    o.IntrospectionEndpoint= "https://localhost:7067/connect/introspect";
    if (o.Events == null) o.Events = new OAuth2IntrospectionEvents();
    o.Events.OnTokenValidated = cntxt =>
    {
        if (cntxt.Principal != null)
        {
            if (cntxt.Principal.Claims != null)
            {
                var scp = cntxt.Principal.Claims.Where(c => c.Type == "scope").FirstOrDefault();
                if ((scp != null) && (!string.IsNullOrEmpty(scp.Value)))
                {
                    var scopes = scp.Value.Split(' ');
                    if (scopes != null && (cntxt.Principal != null) && cntxt.Principal.Identity is ClaimsIdentity identity)
                    {
                        foreach (var scope in scopes)
                        {
                            identity.AddClaim(new Claim("scope", scope));
                        }
                    }
                }
            }
        }
        return Task.CompletedTask;
    };
    o.Events.OnAuthenticationFailed = cntxt =>
    {
        return Task.CompletedTask;
    };
});
;
builder.Services.AddHttpContextAccessor();
#endregion
````
</details>

#### Defining application settings for the OpenIdDict server
39. Start OpenIdDictMvcSvr
40. Login as `admin@gmali.com/Qwerty123$`
<details>
  <summary>Click to show the picture</summary>

![012CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/012CloneRepo.png)
</details>

41. Click `Hamburger`-button and choose 'Application'-menu item
<details>
  <summary>Click to show the picture</summary>

![013CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/013CloneRepo.png)
</details>


42. For the `OidcMvcClient` choose `Edit`-menu item

<details>
  <summary>Click to show the picture</summary>

![014CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/014CloneRepo.png)
</details>

43. Compare setting for the app and json-fragment of the `appsettings.json` of the `OpenIdDictDbMigrator`-project

<details>
  <summary>Click to show the picture</summary>

![015CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/015CloneRepo.png)

</details>

<details>
  <summary>Click to show json</summary>

````json
    {
      "ClientId": "OidcMvcClient",
      "ClientSecret": "OidcMvcClient_secrete",
      "DisplayName": "DisplayName for OidcMvcClient",
      "ConsentType": "explicit",
      "ClientType": "confidential",
      "Requirements": [ "ft:pkce" ],
      "RedirectUris": [ "https://localhost:7170/signin-oidc" ],
      "PostLogoutRedirectUris": [ "https://localhost:7170/signout-callback-oidc" ],
      "Permissions": [ "ept:authorization", "ept:introspection", "ept:logout", "ept:token", "gt:authorization_code", "gt:refresh_token", "rst:code", "scp:email", "scp:profile", "scp:roles", "scp:openid", "scp:subject", "scp:offline_access", "scp:GetCalimsScp", "scp:GetRedirScp" ],
      "DisplayNames": [
        {
          "Key": "ru-Ru",
          "Value": "Имя для OidcMvcClient"
        },
        {
          "Key": "en-US",
          "Value": "DisplayName for OidcMvcClient"
        }
      ]
    },
````

</details>

#### Only Manager and Admin-roles can register new users
44. Login into OpenIdDictMvcSvr as `admin@gmail.com/Qwerty123$` or `manager@gmail.com/Qwerty123$`
45. Make sure `Register`-ref is available

Don't be surprised, this feature is implemented according to the requirements. You can remove this restriction by removing `Authorize`-attribute

````
[Authorize(Roles = $"{OidcIdentityConsts.ManagerRoleName},{OidcIdentityConsts.AdminRoleName}")]
````

#### How to Add and Delete Users
- To add users you should use `Register`-method of of the Server or you should use `OpenIdDictDbMigrator`-utility. 
- You can delete a user using the server UI.

46. Repeat steps 39 to 41 again. Choose `Users`-menu item instead of `Applications`-one.

<details>
  <summary>Click to show the picture</summary>

![016CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/016CloneRepo.png)
</details>

47. On the page with a List of users, click context menu and choose `Delete`-menu item
<details>
  <summary>Click to show the picture</summary>

![017CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/017CloneRepo.png)
</details>

#### Define user rights for the application
You can define user rights for the application directly or assigning user to the group, which defines the rights for the application.

**To define user rights directly**, follow these steps:

48. Repeat the step 46.
49. On the page with a List of users, click context menu and choose `User scopes`-menu item
50. On the page with a List of users scopes, click `Create new`-button, or use context menu to modify, delete ot view the "user scopes".

<details>
  <summary>Click to show the picture</summary>

![018CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/018CloneRepo.png)
</details>

Take a look at the scope for the user `s3@gmail.com` defined for the `OidcMvcClient`-client app. Two `audiences` are set: **OidcWebApiResource** and **OidcWebApiIntrospectionResource**. Two user defined scopes are set: **GetCalimsScp** and **GetRedirScp**

<details>
  <summary>Click to show the picture</summary>

![019CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/019CloneRepo.png)
</details>

**Do not ignory protocol level scopes: openid profile offline_access!**

**Note:** You can add user scopes with `OpenIdDictDbMigrator`-utility as well. Json fragment for the same user and the same app is shown below

<details>
  <summary>Click to show json</summary>

````json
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
        }
      ]
    }
````
</details>

**To define user rights indirectly**, follow these steps:

50. Repeat the step 46.
51. On the page with a List of users, click context menu and choose `User groups`-menu item

**Note:** You can assigne user to groups with `OpenIdDictDbMigrator`-utility as well. Json fragment for `g4@gmail.com`-user is shown below.
User assigned to `OidcMvcClientGrp1` and `OidcMvcClientGrp2` groups.

<details>
  <summary>Click to show json</summary>

````json
    {
      "Email": "g4@gmail.com",
      "Password": "Qwerty123$",
      "UserRoles": [],
      "UserGroups": [ "OidcMvcClientGrp1", "OidcMvcClientGrp2" ],
      "UserScopes": []
    },
````
</details>

#### Define user groups and group rights for the application
52. Repeat steps 39 to 41 again. Choose `User groups`-menu item instead of `Applications`-one.
53. On the page with a List of user groups, click `Create new`-button or use cintext menu to modify, delete or view existing one.

<details>
  <summary>Click to show the picture</summary>

![020CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/020CloneRepo.png)
</details>

54. Use context menu to define group scopes for the user group. The UI is the same as for user scopes.

**Note:** You can define user group and group scopes with `OpenIdDictDbMigrator`-utility as well. Json fragment for `OidcMvcClientGrp3`-group is shown below.

<details>
  <summary>Click to show json</summary>

````json
    {
      "OidcGroupName": "OidcMvcClientGrp3",
      "OidcGroupDisplayName": "Disp name OidcMvcClientGrp1",
      "OidcScopes": [
        {
          "OidcAppName": "OidcMvcClient",
          "OidcScopes": "openid email profile subject roles offline_access GetCalimsScp GetRedirScp",
          "OidcAudiences": "OidcWebApiResource OidcWebApiIntrospectionResource"
        }
      ]
    }
````
</details>

