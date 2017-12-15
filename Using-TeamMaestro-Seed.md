One alternative to get started on your Angular application is to use [TeamMaestro's seed](https://github.com/TeamMaestro/angular-native-seed). Specially if you want to use a single repo for both Web and Mobile branches of your application. **TeamMaestro** includes support for Angular CLI, on the web side, and NativeScript on the mobile side. And that is a pretty simple seed with very little overhead.

So, go ahead and clone that repository, or get a zip copy. Then follow that repository's instructions to get it up and running.

1. After you have the seed up and running, next step is to install JS44D and its dependencies. Run the following on your project root:
```
npm install js44d --save
npm install jquery --save
npm install @types/jquery @types/kendo-ui --save-dev
```

2. Edit `src/app/tsconfig.app.json`, to add `jquery & kendo-ui` type references:
Add this property under the `compilerOptions`: `"types": ["jquery", "kendo-ui"]`. Your `src/app/tsconfig.app.json` should end up looking like this:
```
{
  "extends": "../tsconfig.json",
  "compilerOptions": {
    "outDir": "../out-tsc/app",
    "module": "es2015",
    "baseUrl": "",
    "types": ["jquery", "kendo-ui"]
  },
  "exclude": [
    "test.ts",
    "**/*.spec.ts",
    "**/*.tns.*"
  ]
}
```

3. Edit `src/index.html` to add script references for `jquery & kendo-ui`. Add these lines right before the end of your "body" section, that is, right before `</body>`:
```
    <script src="https://code.jquery.com/jquery-3.2.1.min.js" integrity="sha256-hwg4gsxgFZhOsEEamdOYGBf13FyQuiTwlAQgxVSNgt4=" crossorigin="anonymous"></script>
    
    <script src="http://kendo.cdn.telerik.com/2017.1.118/js/jszip.min.js"></script>
    <script src="http://kendo.cdn.telerik.com/2017.1.118/js/kendo.all.min.js"></script>
```
4. Copy `assets` from `js44d`

5. Install `bootstrap` and edit `style.scss`
Run `npm i bootstrap --save` and then edit `src/style.scss` to add these lines:
```
@import './assets/kendo/kendo.common.css';
@import './assets/kendo/kendo.default.css';

@import './assets/main';

@import '~bootstrap/dist/css/bootstrap.min.css';
@import '~bootstrap/dist/css/bootstrap-theme.min.css';
```

6. Export Data Models from your 4D Structure Tables