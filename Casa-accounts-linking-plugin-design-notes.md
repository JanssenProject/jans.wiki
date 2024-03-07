The accounts linking solution for Casa consists of:

a) The Agama inbound identity [project](https://github.com/JanssenProject/jans/blob/main/docs/agama-catalog/jans/inboundID/README.md)

b) The Casa accounts linking Agama project

c) A Jans Casa plugin

d) A jython script and a custom page

In conjunction the four components above emulate the solution available in Gluu CE. Currently _a_, _b_, and _d_ are complete; only _a_ is  available in Github

***

_a_  contains severals flows that back most of functionality

_b_ has a single flow which is a customization of _a_'s [main](https://github.com/JanssenProject/jans/blob/main/docs/agama-catalog/jans/inboundID/README.md#main-flow) flow. The custom flow is aligned with how foreign identities are stored in Jans (jansExtUid attribute), it links the foreign account to the currently logged in user (in Casa)

_c_ mimics the existing Gluu Casa plugin: a list of identity providers is shown with buttons to link/remove. For the linking functionality, the flow in _b_ is launched (properly parameterized), which in turn reuses _a_ 's flows. The list of displayed providers depends on how _b_'s flow was configured - this is retrieved via config-api. Upon completion the browser is redirected to a Casa plugin page that shows the result of the operation 

_d_ is a customization of the standard Casa authn script and login page to be able to show the list of available providers. _b_'s flow is launched from the custom page 


***

Deployment of the solution is approx. as follows:

- Deploy projects _a_ and _b_
- Configure the identity providers for _b_
- If necessary, code and supply attribute mappings (jar file)
- Deploy plugin _c_
- Add a new redirect uri to Casa client (the page that shows the summary of the linking operation)
- Upload _d_

***

Notes:

- _a_ provides a "generic" flow capable of interfacing with common OpenId/OAuth providers. A flow compatible with Apple is provided too
- At configuration time (project _b_), every provider to support is mapped to one of such "interfacing" flows. If none of those flows can cope with the given provider, administrators will have to write their own flow
- _b_ provides a quick-start configuration template for Google, Github, and Facebook, as well as sample attribute mappings for those providers

_b_'s flow configuration looks more or less like:


```
{

"github": {
  "flowQname": "io.jans.inbound.GenericProvider",
  "displayName": "Github",
  "logoImg": "github.jpg"
  "mappingClassField": "io.jans.inbound.Mappings.GITHUB",
  "oauthParams": { ... }
},

"google": {
  "flowQname": "io.jans.inbound.GenericProvider",
  "displayName": "Google",
  "mappingClassField": "io.jans.inbound.Mappings.GOOGLE"
  "enabled": false,
  "skipProfileUpdate": true,
  "oauthParams": { ... },
  "openIdParams": { ... }
},

...

}
```
