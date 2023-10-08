### Steps
1. Start OpenIdDict server
2. Login as `admin@gmail.com/Qwerty123$`
3. Click `Hamburger`-button ad select `Application`
4. On the page with the list of the aplications select context menu for `OidcMvcClient`-app and chooses `Edit`-menu item

<details>
  <summary>Click to show the picture</summary>

![001ConcentType](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/001ConcentType.png)

</details>

5. On `Edit Aplication` set `Consest type=implicit` and Click `Save`-button

<details>
  <summary>Click to show the picture</summary>

![002ConcentType](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/002ConcentType.png)

</details>

6. Repeat the steps 23 to 25 of the paragrash [Login OidcMvcClient as s3@gmail.com/Qwerty123$](https://github.com/chempkovsky/OpenIdDictMvcSvr/wiki/001%E2%80%90QUICKSTARTS#login-oidcmvcclient-as-s3gmailcomqwerty123)
7. Make sure you do not pass the step 25. (Confirmation step)

<details>
  <summary>Click to show the picture</summary>

![0082CloneRepo](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/0082CloneRepo.png)

</details>

8. Open the file `Index.cshtml` of the `OidcMvcClient`-project
9. Add the line of code `await HttpContext.RevokeRefreshTokenAsync();` right after `if (IsAuthenticated) {` operator at the begining of the file

<details>
  <summary>Click to show the code</summary>

````csharp
    if (User.Identity != null)
    {
        IsAuthenticated = User.Identity.IsAuthenticated;
    }
    if (IsAuthenticated)
    {
        await HttpContext.RevokeRefreshTokenAsync(); // <<<---- add this line
        ...
````
</details>

10. Start OpenIdDict server
11. Repeat the steps 23 to 25 of the paragrash [Login OidcMvcClient as s3@gmail.com/Qwerty123$](https://github.com/chempkovsky/OpenIdDictMvcSvr/wiki/001%E2%80%90QUICKSTARTS#login-oidcmvcclient-as-s2gmailcomqwerty123)
12. After login refresh `Home`-page of the of the `OidcMvcClient`-app
13. Go to the `output`-window of the Visual studio and make sure it prints 'Exception' message 
<details>
  <summary>Click to show the picture</summary>

![003ConcentType](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/003ConcentType.png)

</details>

<details>
  <summary>Click to show Exception text</summary>

````text
OpenIddict.Server.OpenIddictServerDispatcher: Information: The revocation request was rejected because the application 'OidcMvcClient' was not allowed to use the revocation endpoint.
OpenIddict.Server.OpenIddictServerDispatcher: Information: The response was successfully returned as a JSON document: {
  "error": "unauthorized_client",
  "error_description": "This client application is not allowed to use the revocation endpoint.",
  "error_uri": "https://documentation.openiddict.com/errors/ID2078"
}.
````
</details>

14. Repeat the steps 1 to 4 of the current article.
15. Add `Revocation` to the list of the permission (Ctrl+MouseClick)
16. Click `Save`-button
17. After login refresh `Home`-page of the of the `OidcMvcClient`-app
18. Go to the `output`-window of the Visual studio and make sure it prints the message like bellow

<details>
  <summary>Click to show the text</summary>

`````text
OpenIddict.Core.OpenIddictTokenManager: Information: The token '902568cb-9f46-4b2f-8e6a-d7880a0100b1' was successfully revoked.
OpenIddict.Server.OpenIddictServerDispatcher: Information: The response was successfully returned as a JSON document: {}.
`````
</details>

19. Open the file Index.cshtml of the OidcMvcClient-project
20. Remove the line of code `await HttpContext.RevokeRefreshTokenAsync();` right after `if (IsAuthenticated) {` operator at the begining of the file