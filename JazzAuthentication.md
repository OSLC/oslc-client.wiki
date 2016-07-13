
RTC 6.0 still supports OAuth 1.0 (no changes), but also added  OpenID Connect (OIDC), and Kerberos. See:
* [Jazz Server Authentication Explained](https://jazz.net/library/article/75)
* [Jazz Foundation Core Security](https://jazz.net/wiki/bin/view/Main/JFSCoreSecurity#User_Authentication)
* [Authentication of a native client with a Jazz-based application](https://jazz.net/wiki/bin/view/Main/NativeClientAuthentication)
* [Thread](http://open-services.net/forums/viewthread/217/): Tool doesn’t have any login mechanism. what about OAuth implementaion for such kind of tools to integrate with RQM?

Any JTS could be configured with any one of these authentication mechanisms. So clients will need to be able to discover, most likely through HTTP challenge/response, which one to use to connect to a specific server, and may need to be prepared to support them all if it has to interact with many different servers and server versions.

Clients of Jazz applications can make no assumptions about the security mechanism supported by that application, and the security mechanism once discovered might change if the server was reconfigured. 

Clients must be prepared to follow redirects 302, 303 and 307 (and possibly 301, permanent redirection).

These redirects are often encountered before a 401 authentication challenge with requires a response with an Authorization header. Send this response to the service that returned the 401, not the original service.

Clients must be able to maintain and manage a cookie store to keep track of security tokens. This saves authenticate state information to avoid the redirects and re-authentication on every request. 

Clients are responsible for replaying the original request after redirection (if the request had a side effect - POST, PUT, DELETE) and authentication challenges have been addressed.

Clients must generally supports SSL/TLS.

Each of these authentication mechanisms must map the user/group to authentication security roles to the JTS security roles.

## Client to Server Connection Authentication

This generally involves user to application authentication. There are various approaches that can be used.

### Java EE Servlet

Authentication is handled by the web container (WebSphere or Tomcat) for JTS. The CLM applications delegate to the JTS through redirection for authentication.

Supports Form (default), Basic and client certificates.

Mapping to JTS security roles is done by the Java EE container. 

The WEB-INF/web.xml deployment descriptor packaged in the WAR file specifies how the JTS does authentication: specify a secure URL that triggers authentication when accessed, defines security roles, and the form of container authentication (Form, Basic, or Client-Cert).

Request on a URL by a user that is not yet authenticated redirects to /secure/authenticated/identity to trigger authentication. 

JTS issues an access token to the application which is saved in the user’s session cookie so the application can determine if it is already authenticated.

Here are the steps for the client to authenticate. See [How to write a flexible Jazz server client that handles Form or Basic container authentication](https://jazz.net/wiki/bin/view/Main/WritingAJazzClient) for details.

1. Attempt to GET a protected resource, such as the ServiceProviderCatalog describing the server's provided services. This will return status code 200, but will include a x-com-ibm-team-repository-web-auth-msg: authrequired header and set the JSESSIONID cookie.

https://oslclnx2.rtp.raleigh.ibm.com:9443/ccm/oslc/workitems/catalog

2. POST the user credentials to /j_security_check
j_username=&j_password= 
Content-Type: application/x-www-form-urlencoded

https://oslclnx2.rtp.raleigh.ibm.com:9443/ccm/j_security_check?j_username=jamsden&j_password=matjas3cha

You will now be logged in to RTC.

Authentication of a native client with a Jazz-based application 

Kerberos

Default used by Windows servers and clients. Supports single sign-on for Windows users through Windows Active Directory server. 

WebSphere Application Server also supports Kerberos.

Application to application authentication

OAuth 1.0a

Supported by JTS.

Application can make requests of its Friend applications (which have consumers). Bi-directional communication requires Friends in both directions.

Application has allocated key and secret which is used to establish communications with the Friend application.
These are conceptually equivalent to userid and password.

Once the application-to-application communication has been established, users will still need to login. 

When a user makes a request of an application (such as CCM), the user must provide userid and password to identify themselves, and the client the client also needs to provide the key and secret to allow the application to communicate with the JTS to authenticate both in order for the request to succeed.



Open ID Connect (OIDC)

Extends OAuth 2.0. Jazz Security Architecture is a profile of OIDC specifying which optional features are included and some extensions.

Authentication is handled by an OpenID provider (OP or authorization server) Jazz Authorization Server which the application delegate to. Jazz Authorization Server issues a bearer token which can be used by any application configured for the same OP. 

Mapping to JTS security roles is done by the applications. 

No consumer/friend relationships are required, no keys or secrets are needed. When a user authenticates with Jazz Security Architecture SSO, the user is automatically authenticated with all other applications registered on that same OP. Applications can invoke services of other applications on behalf of the user without requiring additional tokens.

Questions

- [ ] Why is application-to-application authentication required? Why isn’t user authentication sufficient. When an application makes a request to another application, it becomes a proxy client for the end user. What does the extra level of Consumer/Friend authentication add? Do servers ever communicate with each other outside the context of a particular user?

OIDC essentially supports this approach for all access through the same OP. Application-to-application interaction could happen for a number of reasons:
* ETL for tracked resource sets
* ??
Servers could be operating on the behalf of:
1. The user who started the server, often root or an administrator. But this would generally not be the user executing any request by the server
2. A functional ID configured and authorized to do a set of specific operations on the behalf of other users
3. Indirectly, the user making the original request that resulted in an application-to-application interaction

- [ ] - [ ] - [ ] Why not abstract user-to-application and application-to-application authentication into a single RESTful service and client interface, then delegate to the various implementations that are supported by the server. Jazz application clients should not need to know how the servers or applications are configured for authentication - a single, uniform interaction should be all that is required. After all, the user only knows the server resource URIs, user id and password. That should be sufficient. Perhaps a client/server implementation of SAML delegating to specific implementations?

The reason is that there is no standard for this that is implemented by all browsers and/or client applications. IBM could create a facade for Jazz based products, and this could be included as part of OSLC. But it would not be implemented in any browser. It might however simplify authentication for application-to-application and other OSLC clients.

- [ ] How to clients discover in a secure, reliable, consistent and hopefully standard way what authentication is required by a specific server?
1. BASIC Challenge - client gets a 401 and resends the request with a WWW-Authenticate: Basic header
2. FORM Challenge - clients gets a 200 response with a respond body containing an HTML page for displaying a login page to the user.
    1. POSTing to j_security _check should only be done in response to a FORM challenge (never proactively)
    2. This response may be difficult to identify. Jazz applications include a X-com-ibm-team-repository-web-auth-msg: authrequired unregistered extension header to indicate the challenge uses FORM authentication
    3. Get the URI context from the target resource and append j_security_check to it, POST to this with the user id and password: POST https://localhost:9443/jts/j_security_check j_username=ADMIN&j_password=ADMIN
    4. Response could be:
        1. there is a header X-com-ibm-team-repository-web-auth-msg, check whether its value is authfailed implies bad credentials
        2. No header but 302
            1. Location header contains /auth/authfailed implies bad credentials
            2. authentication succeeded
        3. 200 authentication succeeded
        4. Anything else -> some other error occurred
    5. Replay the request
    6. Tomcat specific concerns
        1. Server header starts with Apache-Coyote
        2. requires that you only POST to j_security_check  in response to a FORM challenge. It is not possible to proactively POST credentials to Tomcat. container will return 400 if you try this.
        3. Follow any redirects after posting to j_security_check or Tomcat will force you to go trough another redirect before accessing the protected resource. 
3. etc.
In all cases, redirects must be followed.

In summary:

1. There are different approaches for user-to-application and application-to-application authentication.

2. User-to-application utilizes container managed authentication including FORM, BASIC or CLIENT-CERT.

3. Application-to-application supports OAuth1.0a, OpenID Connect or Kerberos.

4. Different application containers have slightly different authentication behaviors - e.g, WebSphere supports proactive FORM based authentication, Tomcat doesn’t. The sequences of redirects and status may also be different.

5. Servers may be configured to support a particular authentication scheme. Clients cannot predict what it might be, and it may change over time.

6. OSLC does not specify a standard for authentication other than to recommend BASIC over SSL or OAuth.

7. A generic client that wants to be able to interact with many servers therefore may need to be prepared to support all 6 of these authentication schemes, and address the container differences.

Browsers don’t know all these details, but can be given code to execute or HTML to render to allow the server to tell the client how to support authentication without knowing anything about it. A dumb client that can be told what to do like browsers. But this is hard to do - requires running JavaScript, interpret HTML, provide UI. Many authentication schemes were designed to assume the browser interaction. 

8. This might need to be done by many clients in many languages and may represent a high barrier to integration adoption.

9. We should consider doing some commonality/variability analysis on the 6 authentication schemes, and see if there is a way of developing an abstract authentication service interface that can factor out the commonality into a service interface and implement the variability in a reusable way (subclasses, facades, mediators, delegation, etc.) and have these provided as reusable modules for clients and servers.


Question summary:

1. Why are client-server and server-server authentication different? Is it because Browser-based clients generally do FORM or UI based interaction while server-to-server don’t use any UI? OAuth is a form of delegated authentication, through multiple servers in a network of interacting servers. Single Sign (SSO) on cannot be assumed. User has to logically log into all of them. Can’t require multiple explicit logins to all of them - so one application should be able to invoke servers on behalf of the user without requiring them to login to all the other servers. OAuth solves this since it allows applications to make requests of each other on behalf of a user with only one login required without requiring SSO (the same user registry, shared tokens). Also don’t want credentials passed around, so your userid and password don’t have to be configured into all these different servers. Servers trust each other, and users trust specific servers to act on their behalf.

2. Are there any plans to create a REST service abstraction to all these authentication approaches that could be used by any client or server so that new applications that need to connect to potentially many JTS instances configured with different authentication protocols can do so without having to develop their own implementations?

No plans in Jazz product development. Might not be possible as a server-side thing. Can’t handle every possible scheme. Kerberos requires  Windows client machine getting a Kerberos ticked from the OS. Can’t move that to a server. No one in the Jazz product team thinks this is a problem.

3. What is the standard approach to discovering what authentication approach(es) are supported by a server? Is challenge/response the only way, or is there a way to do proactive discovery and login?

Everything based on HTTP challenge/response model. Same as FORM and BASIS. Since authentication can be lost anytime (timeout, connection lost, etc.) clients have to be prepared to re-assert authentication credentials at any time. Currently focused on browser based interactions. 

FORM login requires an HTML page that has to be interpreted. Jazz adds the header to tell the client that authrequired. More of that could be done, but reactive approach would still be required. 

j_security_check is standard JEE. Jazz just added the header so that you didn’t need to parse the HTML to see if it looked like a login form.

4. What are the client and server guidelines for choosing and best practices for using these different approaches to authentication? Users have different requirements. Windows and ActiveDirectory and Kerberos would be very different than other platforms. No single best practice. 

5. What is the future direction for authentication? OpenID Connect for everything?

Would like to get rid of OAuth and replace it with OpenID Connect. But could take a long time to effect. Windows environment might think Kerberos is better. We never embraced OAuth 2. and OpenID Connect is an evolution of OAuth2. Client certificates are different, driven by the use of smart cards (device to hold a client certificate) or stored on a laptop. DOD likes smart cards. 
