## Bower
#### Configuration
* .bowerrc - it is Bower (as a tool) configuration file. Used to:
 * configure the name of the folder were Bower installs packages:
```
{
 "directory": <directory-name>
}
```

* bower.json - purpose is two-fold:
 * contains meta-data about the package, that is used when package is published with Bower
 * keeps track of packages installed/referenced using bower (dependencies/devDependencies). Dependencies can be installed using:
```
bower install
```
Bower will install all packages that are not yet installed.

#### Commands
* Install packages specified in bower.json:
```
bower install
```

* Install package (use with --save|--save-dev flags to save changes to bower.json):
```
bower install <package-name>
```
* Uninstall package (use with --save|--save-dev flags to save changes to bower.json):
```
bower uninstall <package-name>
```
* Install specyfic version of a package:
```
bower install <package-name>#<version>
```
* Find out what versions of the package are available:
```
bower info <package-name>
```
* Update all packages
```
bower update
```
* Update single package
```
bower install <package-name>
```
* List all installed packages
```
bower list
```
* Search for package
```
bower search <to-find>
```
* View package's GIT url
```
bower lookup <package-name>
```
* Do clean up of packages that are not listed in bower.json (direct/indirect dependencies)
```
bower prune
```

##### Bower's install options
* Install only regular dependencies, without devDependencies
```
bower install --production
```
* Install package into custom directory
```
bower install <dir-name>=<package-name>
```

##### Bower's cache
Bower uses its cache before fetching packages.
* List cache entries
```
bower cache list
```
* Clean cache
```
bower cache clean
```