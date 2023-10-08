### Steps
1. Go to the  `GetTokenAsync()`-method of the `ClaimsController.cs`-file of the `OidcWebApiResource`-project. This is a demo of using `client_credentials` grant type. `GetTokenAsync()`-method receives access token first. And then, it calls the method of the remote Web Api-service.

<details>
  <summary>Click to show the code</summary>

````csharp
        [HttpGet]
        [Route("[controller]/GetToken")]
        public async Task<string> GetTokenAsync()
        {
            using var httpClient = new HttpClient();
            httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
            var requestData = new[] {
                new KeyValuePair<string, string>("client_id", "OidcWebApiResourceGetToken"),
                new KeyValuePair<string, string>("client_secret", "OidcWebApiResourceGetToken_Secret"),
                new KeyValuePair<string, string>("grant_type", "client_credentials"),
                new KeyValuePair<string, string>("scope", "openid GetCalimsScp"),
                new KeyValuePair<string, string>("audience", "OidcWebApiIntrospectionResource"),
                new KeyValuePair<string, string>("audience", "OidcWebApiResource"),
            };
            using HttpResponseMessage resp = await httpClient.PostAsync("https://localhost:7067/connect/token", new FormUrlEncodedContent(requestData));
            if (resp.IsSuccessStatusCode)
            {
                var json = await resp.Content.ReadAsStringAsync();
                if (json != null) {
                    JsonNode? jo = JsonNode.Parse(json)?.AsObject();
                    if(jo != null)
                    {
                        var accessToken = jo["access_token"]?.ToString();
                        httpClient.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", accessToken);
                        using HttpResponseMessage w_resp = await httpClient.GetAsync("https://localhost:7148/Claims/GetCalims");
                        if (w_resp.IsSuccessStatusCode)
                        {
                            return w_resp.StatusCode + ":" + await w_resp.Content.ReadAsStringAsync();
                        }
                        else
                        {
                            return w_resp.StatusCode + ":" + w_resp.ReasonPhrase ?? "ReasonPhrase is empty";
                        }
                    }
                }
            }
            return resp.StatusCode + ":" + resp.ReasonPhrase ?? "ReasonPhrase is empty"; ;
        }
````
</details>

2. On the OpenIdDic server we should register new application. Please look at the application settings

<details>
  <summary>Click to show the picture</summary>

![001GrantType](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/001GrantType.png)

</details>

3. To test it. 
3.1. Run the OpenIdDictMvcSvr. Do not stop it.
3.2. Run the OidcWebApiResource. Do not stop it.
3.2. Run the OidcWebApiIntrospectionResource. Do not stop it.
3.4 In the broser go to `https://localhost:7298/Claims/GetToken`-URI

The responce should be as follows

<details>
  <summary>Click to show the responce</summary>

````text
OK:[{"value":"true","type":"active"},{"value":"https://localhost:7067/","type":"iss"},{"value":"OidcWebApiResourceGetToken","type":"username"},{"value":"OidcWebApiResourceGetToken","type":"sub"},{"value":"dda3549c-a3fc-4d3a-8dac-6799d903ca71","type":"jti"},{"value":"Bearer","type":"token_type"},{"value":"access_token","type":"token_usage"},{"value":"OidcWebApiResourceGetToken","type":"client_id"},{"value":"1696776021","type":"iat"},{"value":"1696776021","type":"nbf"},{"value":"1696777821","type":"exp"},{"value":"OidcWebApiResource","type":"aud"},{"value":"OidcWebApiIntrospectionResource","type":"aud"},{"value":"OidcWebApiResourceGetToken","type":"name"},{"value":"openid","type":"scope"},{"value":"GetCalimsScp","type":"scope"},{"value":"openid","type":"scope"}]
````

</details>

4. Returning to the ["bad-news" discussion](https://github.com/chempkovsky/OpenIdDictMvcSvr/wiki/001%E2%80%90QUICKSTARTS#bad-news-about-a-single-access-token-for-requesting-data-from-many-resource-servers), please take a look at two "audience"-params

````csharp
                new KeyValuePair<string, string>("audience", "OidcWebApiIntrospectionResource"),
                new KeyValuePair<string, string>("audience", "OidcWebApiResource"),
````

<details>
  <summary>Click to show the picture</summary>

![002GrantType](https://github.com/chempkovsky/OpenIdDictMvcSvr/blob/master/img/002GrantType.png)

</details>
