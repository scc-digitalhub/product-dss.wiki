# Welcome to the Data Services Server product wiki!

This is a fork of WSO2 [product-dss repository](https://github.com/wso2-attic/product-dss).<br>
WSO2 Data Services Server is based on Java OSGi technology, which allows components to be dynamically installed, started, stopped, updated, and uninstalled while eliminating component version conflicts.<br>
Given below are the steps you need to follow to build the product from source code:

1. Git clone the product-level repository https://github.com/coinnovationlab/product-dss.git.<br>
2. Use one of the following commands to build your repository and create complete release artifacts of WSO2 DSS.<br>
* **mvn clean install**                    The binary and source distributions.<br>
* **mvn clean install -Dmaven.test.skip=true**  The binary and source distributions, without running any of the unit tests.<br>
* **mvn clean install -Dmaven.test.skip=true -o**  The binary and source distributions, without running any of the unit tests, in offline mode. This can be done only if you have already built the source`` at least once.<br>

3.  You can find the new binary pack (ZIP file) in the 
<PRODUCT_HOME>/modules/distribution/target directory 
4.  Unzip this file in order to start the configuration of the environment 
5.  Download the JDBC driver for MySQL from https://dev.mysql.com/downloads/connector/j and copy it to <PRODUCT_HOME>/repository/components/lib directory.
6.  Download ther PostgreSQL driver from  https://jdbc.postgresql.org/download.html  and copy it to <PRODUCT_HOME>/repository/components/lib directory.
7.  Open ./repository/conf/carbon.xml and set 2 the value of Offset <Offset>0</Offset>  (optional if you have several WSO2 products installed)
8.  Changing the default database (using mysql instead of h2 default db for WSO2 products)
>  
     mysql -u root -p
     create database dss
     GRANT ALL ON dss.* TO dssadmin@localhost IDENTIFIED BY "dssadmin";
     mysql -u dssadmin -p dss < '<PRODUCT_HOME>/dbscripts/mysql.sql';  OR mysql5.7.sql

9.  Open the <PRODUCT_HOME>/repository/conf/datasources/master-datasources.xml file and locate the `<datasource>` configuration element.<br>
You simply have to update the URL pointing to your MySQL database, the username, and password required to access the database and the MySQL driver details 	 
10.  Run the product in the following modes:<br>
* **Default**  
To start the server, you run the script wso2server.bat (on Windows) or wso2server.sh (on Linux/Solaris) from the bin folder.

        On Windows:        <PRODUCT_HOME>\bin\wso2server.bat --run <br>
        On Linux/Solaris:  sh <PRODUCT_HOME>/bin/wso2server.sh <br>

* **Custom**   (Including Security Integrations with AAC Component)  <br>
      *   In the file _repository/conf/security/authenticators.xml_ put the following xml configuration

> <!-- Example AAC OAUTH2 provider -->
    <Authenticator name="OAUTH2SSOAuthenticator" disabled="false">
	  <Priority>3</Priority>
	  <Config>
	     <Parameter name="OauthProviderName">AAC</Parameter>
	     <Parameter name="LoginPage">/carbon/admin/login.jsp</Parameter>
             <Parameter name="ServiceProviderID">carbonServer</Parameter>
	     <Parameter name="IdentityProviderSSOServiceURL">http://localhost:8080/aac</Parameter>
	     <Parameter name="LandingPage">https://DSS_SERVER:DSS_PORT/carbon/oauth2-sso-acs/custom_login.jsp</Parameter>
	     <Parameter name="RedirectURL">https://DSS_SERVER:DSS_PORT/oauth2_acs</Parameter>
	     <Parameter name="UserProvisioningEnabled">true</Parameter>
	     <Parameter name="TenantProvisioningEnabled">true</Parameter>
	     <Parameter name="TenantDefault">testdomain.com</Parameter>
	     <Parameter name="ProvisioningDefaultRole">DSS_PERMISSON_EXAMPLE</Parameter>
	     <Parameter name="ClientID">YOUR_AAC_CLIENT_ID</Parameter>
	     <Parameter name="ClientSecret">YOUR_AAC_CLIENT_SECRET</Parameter>
  	     <Parameter name="AuthorizationURL">http://localhost:8080/aac/oauth/authorize</Parameter>
	     <Parameter name="TokenURL">http://localhost:8080/aac/oauth/token</Parameter>
	     <Parameter name="CheckTokenEndpointUrl”>http://localhost:8080/aac/resources/access</Parameter>
	     <Parameter name="APIUserInfoURL">http://localhost:8080/aac/basicprofile/me</Parameter>
	     <Parameter name="APIRoleInfoURL">http://localhost:8080/aac/userroles/me</Parameter>
	     <Parameter name="GetRolesOfTokenURL">http://localhost:8080/aac/userroles/token</Parameter>
	     <Parameter name="ApiKeyCheckURL">http://localhost:8080/aac/apikeycheck</Parameter>
	     <Parameter name="MaxExpireSecToken">86400</Parameter>	     
	     <Parameter name="ScopesListUserInfo">profile.basicprofile.me profile.accountprofile.me user.roles.me user.roles.read</Parameter>
	     <Parameter name="ScopesListRoleInfo">user.roles.me user.roles.read</Parameter>
	     <Parameter name="UserNameField">username</Parameter>
	     <Parameter name="RolePrefix">YOUUR_ROLE_PREFIX</Parameter>
	     <Parameter name="RoleContext">YOUR_ROLE_CONTEXT</Parameter>
	     <Parameter name="SelectTenantURL">https://localhost:9444/carbon/oauth2-sso-acs/select_tenant.jsp</Parameter>
             <Parameter name="TenantSelectedURL">https://localhost:9444/forwardtenant</Parameter>
	     <Parameter name="OauthProviderName">AAC</Parameter>
	     <Parameter name="SecurityFilterClass">org.wso2.carbon.dataservices.core.security.filter.ServicesSecurityFilter</Parameter>
	  </Config>
    </Authenticator>
<br>
      * Edit the file repository/conf/tomcat/web.xml by adding the cookie-config tag: <br>

> <session-config>
		<session-timeout>30</session-timeout>
		<cookie-config>
		         <name>JSESSIONID_DSS</name>
		</cookie-config>
	</session-config>
<br>
        *Edit the files  /repository/conf/tomcat/web.xml and  repository/conf/tomcat/carbon/WEB-INF/web.xml by adding the following:
<br>

> <!-- Servlet to forward the user after selecting the tenant -->
	<servlet>
		<servlet-name>SSOForwardSelectedTenant</servlet-name>
                <servlet-class>org.wso2.carbon.identity.authenticator.oauth2.sso.ui.SSOForwardSelectedTenant</servlet-class>
	</servlet>
	<servlet-mapping>
		<servlet-name>SSOForwardSelectedTenant</servlet-name>
		<url-pattern>/forwardtenant</url-pattern>
	</servlet-mapping>

11. You can populate the environment with the default samples inside the product by running:<br>
> cd <PRODUCT_HOME/> samples; ant clean; ant
