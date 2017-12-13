One alternative to get started on your Angular application is to use [TeamMaestro's seed](https://github.com/TeamMaestro/angular-native-seed). Specially if you want to use a single repo for both Web and Mobile branches of your application. **TeamMaestro** includes support for Angular CLI, on the web side, and NativeScript on the mobile side. And that is a pretty simple seed with very little overhead.

So, go ahead and clone that repository, or get a zip copy. Then follow that repository's instructions to get it up and running.

1. After you have the seed up and running, next step is to install JS44D and its dependencies. Run the following on your project root:
```
npm install js44d --save
npm install jquery --save
npm install @types/jquery @types/kendo-ui --save-dev
```

2. Edit `src/app/tsconfig.app.json`, to add `jquery & kendo-ui` type references:
3. Edit `index.html` to add script references for `jquery & kendo-ui`:
4. Install `bootstrap` and edit `style.scss`
5. Copy `assets` from `js44d`
6. Export Data Models from your 4D Structure Tables
