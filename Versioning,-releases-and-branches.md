In the ICAR ADE standard we use semantic versioning 2.0.0 (https://semver.org/). This means that we increase our version number using the following rules:
* change to major version indicates a breaking change
* change to minor version indicates a planned functional release (e.g. new message)
* change to patch version indicates a fix to the specification

Our default branch always points to the latest major version, currently `ADE-1`. This default branch is similar to "master" branches in other git branching strategies and contains the latest stable version. All previous minor or patch version are tagged whenever they are released so they can always be retrieved. Note that minor and patch versions must be backwards compatible; as such you should be able to simply track the `ADE-1` branch and keep it up to date. 

New work, as proposed via the [issue tracker](https://github.com/adewg/ICAR/issues) will be added via pull requests to the `Develop` branch. When the work is deemed sufficiently stable and significant enough in scope, a new release is proposed in the workgroup. If it is decided to create a new release, the Develop branch is merged back into the current major version branch (`ADE-1`) and the version is tagged. 

## How to do a release

### Testing for a release

_This is work in progress, just some raw notes_

To test for the Java client generation, I use the following command lines to see if it compiles:
* `java -jar ~/local/openapi-generator-cli-4.3.1.jar generate -g java --library native -i https://raw.githubusercontent.com/adewg/ICAR/Develop/url-schemes/exampleUrlScheme.json && mvn package`
* `java -jar ~/local/openapi-generator-cli-5.2.0.jar generate -g java --library native -i https://raw.githubusercontent.com/adewg/ICAR/Develop/url-schemes/exampleUrlScheme.json && mvn package`

To test for the Java server, I use the following:
* `java -jar ~/local/openapi-generator-cli-4.3.1.jar generate -g jaxrs-resteasy -i https://raw.githubusercontent.com/adewg/ICAR/Develop/url-schemes/exampleUrlScheme.json && mvn package`
* `java -jar ~/local/openapi-generator-cli-5.2.0.jar generate -g jaxrs-resteasy -i https://raw.githubusercontent.com/adewg/ICAR/Develop/url-schemes/exampleUrlScheme.json && mvn package`


