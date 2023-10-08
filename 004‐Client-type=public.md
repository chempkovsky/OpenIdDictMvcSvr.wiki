#### Steps
1. Repeat the steps 1 to 4 of the [003‐Consest type=implicit and Endopoints with ept:revocation](https://github.com/chempkovsky/OpenIdDictMvcSvr/wiki/003%E2%80%90Consest-type=implicit-and-Endopoints-with-ept:revocation)-article
2. On the `Edit application` page set `Client Type=Public` and remove the `Client Secret`
3. Click `Save`-button
<details>
  <summary>Click to show the picture</summary>

![001ClientPublic](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/001ClientPublic.png)

</details>

4. Start `OidcMvcClient`-app and make sure you can login as `s3@gmail.com/Qwerty123$`
5. Repeat the steps 1 to 4 of the [003‐Consest type=implicit and Endopoints with ept:revocation](https://github.com/chempkovsky/OpenIdDictMvcSvr/wiki/003%E2%80%90Consest-type=implicit-and-Endopoints-with-ept:revocation)-article
6. Set `Concent Type=Explicit` and make sure you login into OidcMvcClient-app with confirmation page
5. Repeat the steps 1 to 4 of the [003‐Consest type=implicit and Endopoints with ept:revocation](https://github.com/chempkovsky/OpenIdDictMvcSvr/wiki/003%E2%80%90Consest-type=implicit-and-Endopoints-with-ept:revocation)-article
8. Set `Concent Type=Implicit` and make sure you login into OidcMvcClient-app without confirmation page

**Note:** We **did remove** `o.ClientSecret = "OidcMvcClient_secrete";` line of code in the `Program.cs` file of the `OidcMvcClient`-project. Please do the same.
<details>
  <summary>Click to show the code</summary>

````csharp
    .AddOpenIdConnect(OpenIdConnectDefaults.AuthenticationScheme, o =>
    {
        o.ClientId = "OidcMvcClient";
        // o.ClientSecret = "OidcMvcClient_secrete";
````
</details>
