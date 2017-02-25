Welcome to the angular2-grid wiki!

# build

```
hide@hidelico-PC MINGW64 ~/github/angular2-grid (master)
$ npm install angular2-grid
npm ERR! Windows_NT 10.0.14393
npm ERR! argv "C:\\Program Files\\nodejs\\node.exe" "C:\\Program Files\\nodejs\\node_modules\\npm\\bin\\npm-cli.js" "install" "angular2-grid"
npm ERR! node v6.9.5
npm ERR! npm  v3.10.10
npm ERR! code ENOSELF

npm ERR! Refusing to install angular2-grid as a dependency of itself
npm ERR!
npm ERR! If you need help, you may report this error at:
npm ERR!     <https://github.com/npm/npm/issues>

npm ERR! Please include the following file with any support request:
npm ERR!     C:\Users\hide\github\angular2-grid\npm-debug.log

```

このデモをやるには、必要ないインストールでした。
というのも、このForkしたリポジトリは「angular2-grid」本体です。

## typing

```
 npm install -g typings 
```

http://qiita.com/literalice/items/d83249a5646abcb0bec6

```
hide@hidelico-PC MINGW64 ~/github/angular2-grid (maekawa)
$ typings install
typings WARN enoent Path "C:\Users\hide\github\angular2-grid\typings.json" is missing

`-- (No dependencies)

```

## gulp

```
npm install -g gulp
```

```
$ npm install -g gulp
npm WARN deprecated minimatch@2.0.10: Please update to minimatch 3.0.2 or higher to avoid a RegExp DoS issue
npm WARN deprecated minimatch@0.2.14: Please update to minimatch 3.0.2 or higher to avoid a RegExp DoS issue
npm WARN deprecated graceful-fs@1.2.3: graceful-fs v3.0.0 and before will fail on node releases >= v7.0. Please update to graceful-fs@^4.0.0 as soon as possible. Use 'npm ls graceful-fs' to find it in the tree.
C:\Users\hide\AppData\Roaming\npm\gulp -> C:\Users\hide\AppData\Roaming\npm\node_modules\gulp\bin\gulp.js
C:\Users\hide\AppData\Roaming\npm
`-- gulp@3.9.1


hide@hidelico-PC MINGW64 ~/github/angular2-grid (maekawa)
$ which gulp
/c/Users/hide/AppData/Roaming/npm/gulp

hide@hidelico-PC MINGW64 ~/github/angular2-grid (maekawa)
$
```

```
hide@hidelico-PC MINGW64 ~/github/angular2-grid (maekawa)
$ gulp build
[14:55:32] Local gulp not found in ~\github\angular2-grid
[14:55:32] Try running: npm install gulp

hide@hidelico-PC MINGW64 ~/github/angular2-grid (maekawa)
$

```

```
npm install gulp --save
```

```
hide@hidelico-PC MINGW64 ~/github/angular2-grid (maekawa)
$ gulp build
[14:56:54] No gulpfile found

hide@hidelico-PC MINGW64 ~/github/angular2-grid (maekawa)
$

```

fixed_items branch

```
hide@hidelico-PC MINGW64 ~/github/angular2-grid (maekawa_2)
$ gulp build
module.js:471
    throw err;
    ^

Error: Cannot find module 'del'
    at Function.Module._resolveFilename (module.js:469:15)
    at Function.Module._load (module.js:417:25)
    at Module.require (module.js:497:17)
    at require (internal/module.js:20:19)
    at Object.<anonymous> (C:\Users\hide\github\angular2-grid\gulpfile.js:1:73)
    at Module._compile (module.js:570:32)
    at Object.Module._extensions..js (module.js:579:10)
    at Module.load (module.js:487:32)
    at tryModuleLoad (module.js:446:12)
    at Function.Module._load (module.js:438:3)

hide@hidelico-PC MINGW64 ~/github/angular2-grid (maekawa_2)

```

これは、このブランチに移動した後、npm install してから、gulp build すればいけました。

## Demo App

```
cd demo
npm install
npm start
```

http://localhost:3000/
