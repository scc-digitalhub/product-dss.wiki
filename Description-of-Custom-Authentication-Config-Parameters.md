
> <Parameter name="PROPERTY-NAME">PROPERTY-VALUE</Parameter> <br>

| PROPERTY-NAME | DESCRIPTION |
| --- | --- |
| OauthProviderName | The name of the provider that will appear on the login button |
| LoginPage | The default login page |
| IdentityProviderSSOServiceURL | The URL of the OAUTH2 provider |
| LandingPage | The custom login page that contains the ‘Login With’ button.If empty it will directly  redirect to the IdentityProviderSSOServiceURL |
| RedirectURL | The callback page where the service redirects the user-agent after an authorization code is granted |
| UserProvisioningEnabled | Boolean value to create or not the user on the fly if it doesn’t exist |
| TenantDefault | The default tenant to whom attach the users if the tenant doesn’t exist |
| TenantProvisioningEnabled | Boolean value to create or not the tenant on the fly if it doesn’t exist. If the value is false then the user will belong to the TenantDefault |
| ProvisioningDefaultRole | The default roles to which will belong the users created on the fly. |
| ClientID | The Clientid value of the Client Application |
| ClientSecret | The ClientSecret value of the Client Application |
| AuthorizationURL | The API authorization endpoint |
| TokenURL | The API token endpoint: the application requests an access token from the API, by passing the authorization code along with the authentication details, including the client secret, to the API token endpoint. |
| TokenURL | The API token endpoint: the application requests an access token from the API, by passing the authorization code along with the authentication details, including the client secret, to the API token endpoint. |
| TokenURL | The API token endpoint: the application requests an access token from the API, by passing the authorization code along with the authentication details, including the client secret, to the API token endpoint. |


ClientSecret
The ClientSecret value of the Client Application
AuthorizationURL
The API authorization endpoint
TokenURL
The API token endpoint: the application requests an access token from the API, by passing the authorization code along with the authentication details, including the client secret, to the API token endpoint.
CheckTokenEndpointUrl
The endpoint to get the information regarding the generated token.
GetRolesOfTokenURL
The endpoint to check the validity of the token provided in the odata/rest requests.
ApiKeyCheckURL
The endpoint to check the validity of the apiKey provided in the odata/rest requests.
MaxExpireSecToken
The period of expiration of the  client_credentials token if this is a unlimited generated token.The token is being saved in Cookies and can be regenerated according to the expire_in parameter if this is >0 or if it is unlimited it will be regenerated after $MaxExpireSecToken seconds.
APIUserInfoURL
The URL to call the API that gives information about the user profile
APIRoleInfoURL
The URL to call the API that gives information about the roles of the user
ScopesListUserInfo
Specifies the level of access that the application is requesting 
UserNameField
The name of the field that contains the username from the APIUserInfoURL request
RoleContext
The context that the roles must have in order to be considered inside the DSS installation (ex: components/dss.super)
SelectTenantURL
The redirection page to select the desired tenant to whom belongs the user
TenantSelectedURL
The servlet name to select the desired tenant to whom belongs the user
SecurityFilterClass
The name of the class that implements the security filter of the odata/rest requests
