## OData requests 
1. If the data service is inside the super tenant:
   > `https://mydomain.com/dss_proxy_context_path/odata/ODataSampleService/default/$metadata`
2. If the data service is inside a specific tenant
   > `https://mydomain.com/dss_proxy_context_path/odata/t/domain.com/ODataSampleService/default/$metadata`


## REST Requests 
1. If the data service is inside the super tenant:
   > `https://mydomain.com/dss_proxy_context_path/services/AccountDetailsService/Account?AccountId=1`
2. If the data service is inside a specific tenant
   > `https://mydomain.com/dss_proxy_context_path/services/t/domain.com/AccountDetailsService/Account?AccountId=1`



