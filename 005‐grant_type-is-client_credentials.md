### Steps
1. Go to the  `GetTokenAsync()`-method of the `ClaimsController.cs`-file of the `OidcWebApiResource`-project. This is a demo of using `client_credentials` grant type.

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

