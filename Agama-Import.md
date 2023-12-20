Re-use and portability is one of the most important business goals of Agama. Initially we thought that a developer would fork a project from the Agama Lab **Explore Catalog**, make some changes, and Release their own version. But what we've discovered is that we may need to actually Trigger flows from parent projects, without making any modifications (and it may be too late to fork that project and use it as the base). For example, in a flow that calls an OpenID Provider, the developer may want to Trigger [io.jans.inbound.oauth2.AuthzCodeWithUserInfo](https://github.com/GluuFederation/agama-openid/blob/main/code/io.jans.inbound.oauth2.AuthzCodeWithUserInfo.flow). Right now there is no good way to do this other then copying all the assets into your project.

What if we change the folder structure of a `.gama` to this: 

```
├── code/
├── lib/
├── web/
     ├── gluufederation/agama-openid/       <--- github_id and project to avoid collissions
├── project.json   
├── LICENSE        
└── README.md
```

Questions:

* The code and lib should be namespaced. It's only the web folder we need to namespace. Although perhaps we could also add folders to the lib folder? 
* Where is the schema for project.json? Is this versioned?
* Would we add a field in project.json for "parent_projects" or something like that? 
* Impacts to Agama Lab UI? When you add a Parent Project from the Catalog, it copies the assets into your project? What about updates to the parent_project? Would Agama Lab automatically fetch any updates?  
* Impacts to project publication process? For example, we should perhaps not allow derivative projects in Agama Lab... `parent_projects` must be null.
