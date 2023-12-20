Re-use and portability is one of the most important business goals of Agama. Initially we thought that a developer would fork a project from the Agama Lab **Explore Catalog**, make some changes, and Release their own version. But what we've discovered is that we may need to actually Trigger flows from parent projects, without making any modifications (and it may be too late to fork that project and use it as the base). For example, in a flow that calls an OpenID Provider, the developer may want to Trigger [io.jans.inbound.oauth2.AuthzCodeWithUserInfo](https://github.com/GluuFederation/agama-openid/blob/main/code/io.jans.inbound.oauth2.AuthzCodeWithUserInfo.flow). Right now there is no good way to do this other then copying all the assets into your project.

To solve this, we could make a few changes to the archive and metadata.

### `.gama` structure

```
├── code/
├── lib/
├── web/
     ├── gluufederation/agama-openid/       <--- github_id and project to avoid collissions
├── project.json   
├── LICENSE        
└── README.md
```

### `projects.json` metadata

```
{
  "projectName": "A unique name that will be associated to this project",
  "author": "A user handle that identifies you",
  "description": "Other relevant data can go here",
  "type": "",
  "configs": {
    "com.foods.sweet": {
        "prop1": "secret",
        "prop2": [1, 2, 3]
    }
  },
  "noDirectLaunch": [ "test" ]
  "parent_project": { 
      "GluuFederation/agama-pw": {"version": "1.9.42"},
      "GluuFederation/agama-openid": {"version": "3.3.2"}
  }
}
```

Questions:

* Should we also add optional parent-folders to `lib`? 
* Impacts to Agama Lab UI? When you add a Parent Project from the Catalog, it copies the assets into your project? What about code updates to the `parent_project`? Can the developer should see a notification about available updates, and choose to apply them?
* Impacts to project publication process? For example, we should perhaps not allow derivative projects in Agama Lab... `parent_project` must be null.
