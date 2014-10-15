# Necessary installation for the project

- Git : http://git-scm.com/downloads
- Git client: Optionnal, http://git-scm.com/downloads/guis
             - Suggested: Github client, [Tortoise Git for windows](https://code.google.com/p/tortoisegit/wiki/Download)
- Node.Js : http://nodejs.org/  and select "Install"
- python v2.7.x^ : https://www.python.org/downloads/
- Typescript :  (Using npm) npm install -g typescript
                (Reference) http://www.typescriptlang.org/#Download 
- Tsd-Link : `npm install Cellule/Tsd-link -g`
- Clone projects : 
```
$ git clone https://github.com/my-koop/service.website.git
$ npm link ./service.website
$ tsd-link group -g mykoop -c service.website/tsd.json
$ git clone https://github.com/my-koop/module.database.git
$ npm link ./module.database
$ tsd-link group -g mykoop -c module.database/tsd.json
$ git clone https://github.com/my-koop/module.inventory.git
$ npm link ./module.inventory
$ tsd-link group -g mykoop -c module.inventory/tsd.json
$ tsd-link group update -g mykoop
```

# To work in Visual Studio 2013
- Typescript : http://www.microsoft.com/en-us/download/details.aspx?id=43721 
- VS Tools   : http://nodejstools.codeplex.com/
- To launch .bat file within Visual Studio : http://stackoverflow.com/a/5606276
- Build solution to compile .ts in .js
- Run batch file `RunAll.bat`

# To Work in Sublime text 3
- Download : http://www.sublimetext.com/3
- Package control : https://sublime.wbond.net/installation
- typescript add ins : until `https://github.com/Railk/T3S/pull/63` is not resolved
```
$ git clone https://github.com/Phaiax/T3S.git
$ cd T3S
$ git checkout -b origin/improvements
Then paste the folder to
Windows : C:\Users\USERNAME\AppData\Roaming\Sublime Text 3\Packages
```
Once the pull request has been resolved, follow
http://www.macdrifter.com/2012/08/install-sublime-packages-from-github.html
with https://github.com/Railk/T3S.git
