## Defining Modules

pitcher Modules are defined by declaring a class that implements `pitcher.Module`.  Multiple modules can be included in a single file, or an individual module can be writing per file.  Either way, **all pitcher.Module classes most be exported as a name** in the containing file.

Good:
```typescript
import pitcher = require("pitcher");

export class AppModule implements pitcher.Module {
}
```

Won't work:
```typescript
import pitcher = require("pitcher");

class AppModule implements pitcher.Module {
}
exports = AppModule;
```

Furthermore, pitcher currently does **not generate modules for inheriting classes**.  

## Generation

After writing your modules, you'll need to configure pitcher to find and rewrite them to use the `pitcher.Builds` interface.  You shouldn't need to use `pitcher.Builds` directly. You can find more information on the  [code generation](codegen) page.

## Including other modules

pitcher Modules can include other modules, combining all the [providers](providers) of the included modules and their transient includes as well together.   You do this by simply adding the included Module classes in the property "includes".

```typescript
export class AppModule implements pitcher.Module {
  includes = [DatabaseModule];
  providesServer = Server;
}

export class ConfigModule implements pitcher.Module {
  providesConfig = Config;
}

export class DatabaseModule implements pitcher.Module {
  includes = [ConfigModule];
  providesDb = Database;
}
```

In this case, the AppModule will include all the providers of DatabaseModule and ConfigModule instantiated in addition to its own.  Hence, it would provide the following

1. `server:Server`
2. `config:Config`
3. `db:Database`

## Name conflicts

Because providers are considered "global" within their combined dependency graph, their names must be unique.  If any included module also defines a provider by the same name, the two will conflict and produce an error during code generation.  

## Overrides

When constructing an object graph with pitcher, you can define a number of explicit modules that can override the default providers for that graph.  This is perfect for applying test or development specific service overrides.

```typescript
export class FakeDatabaseModule implements pitcher.Module {
  providesDb = MyFakeDB;
}

pitcher.forEntry(new AppModule()).build(new FakeDatabaseModule());
```

Furthermore, override modules can be used to provide non default arguments to configure smaller details of an object graph.  See the related [providers documentation](providers#providers-as-constructor-arguments).

```typescript
export class AppModule implements pitcher.Module {
  includes = [DatabaseModule];
}

export class DatabaseModule implements pitcher.Module {
  constructor(public providedUrl = "mysql://localhost:8010/mydb") {}
  includes = [ConfigModule];
}

pitcher.forEntry(new AppModule())
  .build(new DatabaseModule("mysql://someremote.com/mydb"));
```