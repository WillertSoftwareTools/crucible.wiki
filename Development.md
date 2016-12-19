# Overview
The repository consists of 2 Fisheye/Crucible plugins.
* `extended-api` provides extra REST API routes that are not exposed by vanilla FeCru. The plugin is present because 
the report plugin was originally planned as stand alone java app querying the REST API. It might be useful for someone.
* `report-plugin` generating reports.

# Structure
| Resource                                    | Description |
|:--------------------------------------------|--------------------|
|`├── LICENSE.md`                             |                    |
|`├── README.md`                              |                    |
|`├── extended-api`                           | Plugin: addition REST API routes |
|`│   ├── README.MD`                          |                    |
|`│   ├── pom.xml`                            | POM of the plugin                   |
|`│   ├── src`                                |                    |
|`│   │   ├── main`                           |                    |
|`│   │   │   ├── java`                       | code                   |
|`│   │   │   └── resources`                  | metadata/plugin descriptor                   |
|`│   │   └── test`                           |                    |
|`│   │   │   └── java`                       | tests                   |
|`│   └── target`                             | Maven build dir                   |
|`│       ├── classes`                        |                    |
|`│       ├── extended-api-1.0-SNAPSHOT.jar`  | The built plugin is located here by mvn                   |
|`│       ├── fecru`                          | FeCru instance is installed here by mvn                   |
|`│       ├── generated-sources`              |                    |
|`│       ├── maven-archiver`                 |                    |
|`│       ├── maven-status`                   |                    |
|`│       ├── surefire-reports`               |                    |
|`│       ├── test-classes`                   |                    |
|`│       └── test-dist.zip`                  |                    |
|`├── pom.xml`                                | Parent/Project POM                   |
|`└── report-plugin`                          | Plugin: report generation                   |
|`    ├── lib`                                | libraries that are not available in a public repo                  |
|`    │   └── jlr.jar`                        | library to use velocity in templates and generate pdf                   |
|`    ├── pom.xml`                            | POM of the plugin                   |
|`    ├── report-plugin.iml`                  |                    |
|`    ├── src`                                |                          |
|`    │   ├── main`                           |                    |
|`    │   │   ├── java`                       | code                   |
|`    │   │   └── resources`                  | metadata/plugin descriptor/templates                   |
|`    │   └── test`                           |                    |
|`    │   │   └── java`                       |                    |
|`    └── target`|                            |                    |
|`        ├── classes`|                       |                    |
|`        ├── dependency-maven-plugin-markers`|                    |
|`        ├── fecru`                          |                    |
|`        ├── generated-sources`              |                    |
|`        ├── maven-archiver`                 |                    |
|`        ├── maven-status`                   |                    |
|`        ├── reportplugin-1.0-SNAPSHOT.jar`  |                    |
|`        └── test-dist.zip`                  |                    |

# Getting Started
## Environment
The following tools are required:
 * Java JDK
 * Atlassian SDK

Atlassian SDK comes with its own mvn called `atlas-mvn`. [Configure your IDE](https://comsysto.github.io/kitchen-duty-plugin-for-atlassian-jira/tutorial/02-step-00-getting-started/) to use this bin.

Check your installation with:


```text
$ atlas-version 
ATLAS Version:    6.2.9
ATLAS Home:       /Applications/Atlassian/atlassian-plugin-sdk-6.2.9
ATLAS Scripts:    /Applications/Atlassian/atlassian-plugin-sdk-6.2.9/bin
ATLAS Maven Home: /Applications/Atlassian/atlassian-plugin-sdk-6.2.9/apache-maven-3.2.1
AMPS Version:     6.2.6
--------
Executing: /Applications/Atlassian/atlassian-plugin-sdk-6.2.9/apache-maven-3.2.1/bin/mvn --version -gs /Applications/Atlassian/atlassian-plugin-sdk-6.2.9/apache-maven-3.2.1/conf/settings.xml
Java HotSpot(TM) 64-Bit Server VM warning: ignoring option MaxPermSize=256M; support was removed in 8.0
Apache Maven 3.2.1 (ea8b2b07643dbb1b84b6d16e1f08391b666bc1e9; 2014-02-14T18:37:52+01:00)
Maven home: /Applications/Atlassian/atlassian-plugin-sdk-6.2.9/apache-maven-3.2.1
Java version: 1.8.0_111, vendor: Oracle Corporation
Java home: /Library/Java/JavaVirtualMachines/jdk1.8.0_111.jdk/Contents/Home/jre
Default locale: de_DE, platform encoding: UTF-8
OS name: "mac os x", version: "10.11.6", arch: "x86_64", family: "mac"
```

## Project Files
Get the project files

`git clone git@github.com:WillertSoftwareTools/crucible.git`

Open the project directory `crucible` in your IDE. Import the parent POM to your IDE.
All dependencies (incl. development instance of FeCru) are going to be downloaded.

Tasks commonly used:
 * `fecru:debug` to start the server with debug interface
 * `package` to build the plugin as jar (it is reloaded by fecru every time the jar is changed. The mechanism is called `quickreload`)

Debugger:
 * Attach your remote debugger via socket to `localhost:5005`.
 
## Setup git
I prefer to use public key authentication for GitHub. If you have not set it up already here is a compact guide. 
You might not need this if you have a single GitHub Account.
The guide aims to provide different authentication methods for multiple GitHub accounts on the same device.:

### Generate a new key

`ssh-keygen -t rsa -C "example@example.com"`

As location choose `~/.ssh/id_rsa_<githubuser>_github_<devicename>` (recommendation)

### Add the key to your ssh-agent

`ssh-add ~/.ssh/id_rsa_<githubuser>_github_<devicename>`

### Add the key to your GitHub account

[Help Page](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/) (of course use the just generated key)


### Configure the ssh

`nano ~/.ssh/config`

```
Host <githubuser>.github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_rsa_<githubuser>_github_<devicename>
    IdentitiesOnly yes
```

### Test your setup
`ssh -T git@<githubuser>.github.com` This validates your key is associated with the should print
`Hi <githubuser>! You've successfully authenticated, but GitHub does not provide shell access.`

### Associate the project with your key
To let git also use this url overwrite the origin url.
```
git remote set-url origin git@<githubuser>:WillertSoftwareTools/crucible
```

### Configure user details
```
git-config --local user.name <githubuser>
git-config --local user.email <githubemail>
```

# Contribute
Get familiar with the [*GitHub Flow*](https://guides.github.com/introduction/flow/).

## Step-by-Step

1. Fork the repository
2. Create a new feature branch
1. Commit your changes on your feature branch.
2. Checkout master: `git checkout master`
3. Update master: `git pull`
4. Switch back to your feature branch: `git checkout <featurebranch>`
5. Rebase master on top of your feature branch: `git rebase master`
6. Resolve any conflicts that arise (if any).

If you to want your work into origin master:
You do not have any access to origin except by pull requests.

1. Push to your fork: `git push <featurebranch>`
2. Create Pull Request
3. Wait for feedback, push fixes to the pull request.
