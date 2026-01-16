# i18next-chained-backend typescript bug

```console
% npm run build

> i18next-chained-backend-typescript@1.0.0 build
> tsc

src/index.ts:5:8 - error TS2345: Argument of type 'typeof import("/path/to/node_modules/i18next-chained-backend/index")' is not assignable to parameter of type 'Module | NewableModule<Module> | Newable<Module>'.

5   .use(Backend)
         ~~~~~~~


Found 1 error in src/index.ts:5
```
