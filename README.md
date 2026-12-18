# À propos d'ode-ts-client
    
* Licence : [AGPL v3](http://www.gnu.org/licenses/agpl.txt) - Copyright Edifice
* Financeur(s) : Edifice
* Développeur(s) : Edifice
* Description : framework front Edifice pour les applications AngularJS / Bootstrap.

***

This client-side library exposes frameworks for interacting with [entcore-based servers APIs](https://github.com/edificeio/entcore).
It is written in typescript, with minimal dependencies (axios, rxjs and core-js).

As rule of thumb, **ode-ts-client never uses any browser-related technology** (no HTMLElement, Document, navigator...). 
It focus exclusively on data exchange with the servers.

* [IConfigurationFramework](docs/interfaces/IConfigurationFramework.md) is composed of 3 layers
  * Platform (apps, theme, analytics, i18n...)
  * School
  * User (preferences)

* [ISession](docs/interfaces/ISession.md) of the connected user
  * user
  * description
  * currentLanguage
  * notLoggedIn
  * avatarUrl
  * currentApp (the one which initialized the framework)
  * hasWorkflow
  * hasRight

* [INotifyFramework](docs/interfaces/INotifyFramework.md) for async messages
  * onLangReady
  * onSessionReady
  * onSkinReady
  * onOverridesReady
  * promisify (generic for creating/resolving/rejecting a Promise)
  * events (a publish/subscribe event broker)

* [ITransportFramework](docs/interfaces/ITransportFramework.md) wraps the HTTP protocol

* [IExplorerFramework](docs/interfaces/IExplorerFramework.md) to look for resources

* [IWidgetFramework](docs/interfaces/IWidgetFramework.md) dedicated to widgets conf/prefs

* and specific app frameworks for modeling their data
  * [ITimelineApp](docs/interfaces/ITimelineApp.md)
  * ...

## Documentation

[Browse the full API documentation here](docs/modules.md)

## Quickstart for developers

```
git clone ode-ts-client
./build.sh clean init
```
...code...

```
./build.sh build
```
or
```
./build.sh --springboard=your_local_springboard watch
```

Note : the `watch` npm script still calls `rollup -c --watch`, but the repository has no rollup configuration anymore (the build uses Vite, `scripts/build.mjs`), and `build.sh` reads a `gradle.properties` file that is not versioned. Both must be fixed before `watch` can work.

## Usage of the IExplorerFramework

Example for the Blog application :

```typescript
import { ExplorerFrameworkFactory, IExplorerContext, APP, RESOURCE, ISearchParameters, IContext, GetResourcesResult } from "ode-ts-client";
/* ... */
const explorer:IExplorerContext = ExplorerFrameworkFactory.instance().createContext( [RESOURCE.BLOG], APP.BLOG );
const searchParams:ISearchParameters = explorer.searchParameters;
/*... tweak searchParams if needed...*/
const context:IContext = await explorer.initialize();

/* Now, access the context. It contains the first results page, and all available filters, preferences... */

/*... tweak searchParams if needed (paging)...*/
explorer.getResources().then( (result:GetResourcesResult) => {
    /* Use result */
});
```

It is also possible to observe (RxJS) the resultsets asynchronously, as they are generated :
```typescript
import { Subscription } from "rxjs";
/* ... */
let subscription:Subscription = explorer.latestResources().subscribe({
    next: result => { 
        /* Now, access the result.output */;
    }
});
/* ...elsewhere...*/
if( subscription ) {
    subscription.unsubscribe();
}
```
## Additional developers notes

4 additional libs are installed by the ```./build.sh init``` command.
* [Vite](https://vitejs.dev/) to generate JS bundles (`scripts/build.mjs`).
* [jasmine](https://jasmine.github.io/api/3.6/) for unit-testing.
* [Typedoc](https://typedoc.org/guides/doccomments/) to generate the markdown documentation, in **/docs**, from the Typescript comments in source code.
* [husky](https://github.com/typicode/husky) is installed by the `prepare` script, but the repository defines no hook (no `.husky/` folder) : tests and `/docs` are **not** run or regenerated automatically before commits.

The ```./build.sh build``` command will populate the **/dist** directory
* **/dist/ode-ts-client.js** : UMD bundle
* **/dist/ode-ts-client.mjs** and **/dist/ode-ts-client.esm.js** : ES modules

So, **you'll just have to write nice documented code, and unit tests** where needed !
