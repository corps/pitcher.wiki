Providers are objects that create and "provide" singleton objects for your app.  They are configured by declaring properties on [modules](modules).

## Defining a provider

To define a service provider, create a property or method inside a module that is capable of constructing your singleton or config value.  For example

```typescript
export class Module implements pitcher.Module {
  providesLoggedInUser() {
    return new User("jed");
  }
}
```

Typescript defaults methods and properties to access public, so it isn't stated so above, however this is important, as **providers must be public** for pitcher to use them.

In the above case, the name of the provider, `providesLoggedInUser`, is composed of 3 configurable parts:

1.  `provide` simply tells pitcher that the provider should only be configured once, with a single value.  This is opposed to **[contribute](#collection-providers)**.
2. `s`, the suffix to the verb `provide`, simply tells pitcher that the property in question is either a function that should be called, or a class that should be constructed.  This is opposed to **[d](#given-providers)**.
3. `LoggedInUser` defines the name of the provider.  Pitcher will reduce the casing of the first character, `L`, so the resulting name will be `loggedInUser`.

The resulting method will be called, and it's return value will be "provided" to any dependents.

## Consuming providers

Once you've defined some providers, you'll want to use them.  There are two main ways a provider is consumed:

1.  Via accessing the [object graph](runtime#instantiating-the-object-graph) directly.
  
   ```typescript
   var myGraph = pitcher.build(new AppModule());
   var [user, err, cb] = myGraph.loggedInUserProvider.get();
   ```
2.  As dependencies of other providers.  When defining your provider functions or constructors, each argument's name is used to match with a provider by the same name.

   ```typescript
   export class Module implements pitcher.Module {
     providesLoggedInUser(loggedInUserName:string) {
       return new User(loggedInUserName);
     }
     providesLoggedInUserName() {
       return "job@apple";
     }
   }
   ```

## Providers as constructors

You can also declare providers as classes, rather than functions, that will be instantiated using `new`.  

```typescript
export class Module implements pitcher.Module {
  providesLoggedInUser = User;
}
```

In this case, `loggedInUser` will be constructed via the `User` constructor.

## Collection Providers

Providers that use the prefix `provide` may only be defined by a single Module at a time, and have a single definition.  However, there are many use cases for so-called "inverse of control" patterns, where you may want to provide multiple, specialized components to a more general one.  For that, there is the `contribute` prefix.  These are called collection providers.

Collection providers are analogous to `Set` providers in dagger.  They coalesce a groups of singletons under the same name together.  Unlike `Set` providers, however, **collection providers are arrays**, and those does not provide de-duping by default.  Furthermore, the order of entries in the array, naturally, are not sorted by default.  

An example of using a collection provider is when an http server may want more specialized modules to provide different "endpoint" singletons independently.

```typescript
export class ServerModule {
  // When returning an empty array, Typescript requires a type annotation
  contributesEndpoints():Endpoint[] { return []; }
  
  providesServer(endpoints:Endpoint[]) { 
    return http.newServer(endpoints);
  }
}

export class LoginModule {
  contributesEndpoints() {
    return [new Endpoint("/login", () => "You are logged in"),
            new Endpoint("/logout", () => "You are logged out")];
  }
}

export class PublicSiteModule {
  contributesEndpoints() {
    return [new Endpoint("/", () => "The homepage!")];
  }
}

export class AppModule {
  includes = [ServerModule, LoginModule, PublicSiteModule];
}
```

Because each of the included modules all define a `contributesEndpoints`, the result of concatenating all those endpoint arrays together will be provided to the server. 

## Given providers

While most singletons need to have their instance created via a function or constructor, some singletons are simple values.  This is especially common for configuration.  You can replace the verb suffix `s` used in `provides` or `contributes` with `d` (ie, `provided` and `contributed`) to configure a provider as "given", such that the value is used "as is".

```
export class EnvModule {
  providedConfigFilePath = "/etc/services.d/myservice.ini";
  providesConfig(configFilePath:string) {
    return fs.readFileSync(configFilePath);
  }
}
```

Given providers are also useful in that **you can define both a given and non-given provider at the same time**, under the condition that **both the given and non-given provider exist on the same Module**.  

In this case, **the non-given provider will be invoked only when the given provider is === undefined**.

This is useful when combined with [constructor declared properties](#providers-as-constructor-arguments).

## Providers as constructor arguments

Modules can be constructed explicitly, and thus, be provided arguments to help configure your object graphs.  This, combined with given providers, is very useful for simple configuration.

```typescript
export class ConfigModule implements pitcher.Module {
  constructor(public providedConfigFilePath?:string) {}
  
  providesConfigFilePath() {
    return process.env["HOME"] + "/config.ini";
  }
}
```

In this case, the default constructor for ConfigModule will provide a configFilePath by invoking providesConfigFilePath.  However, when constructing a graph with an explicit ConfigModule instance,

```typescript
pitcher.forEntry(new AppModule()).build(new ConfigModule("my/config/path"));
```

The given path `my/config/path` will be provided instead.  See the related documentation on [creating object graphs with overrides](https://github.com/corps/pitcher/wiki/runtime#providing-override-modules).

## Asynchronous providers

Most services should be constructed synchronously, so that your app is immediately responsive.  However, there are cases where you may require asynchronous work before you can start your app.  In this case, you can annotate a provider method to return a pitcher.Promise to allow asynchronous resolution.

```typescript
class AppModule {
  providesDatabaseConnection():pitcher.Promise<DBConnection> {
    return database.establishConnection();
  }

  providesWorker(databaseConnection:DBConnection) {
    return () => { 
      databaseConnection.doSql("BLAH BLAH BLAH");
    };
  }
}
```

In this case, the provider "worker" will await a successfully resolved databaseConnection before constructing itself.  When you retrieve the worker from the object graph, you can provide a callback to be invoked when the provider is ready or has failed.

```typescript
var graph = pitcher.build(new AppModule());

graph.workerProvider.get((worker, err) => {
  if(err) { console.error("Failed to start worker!", err); } 
  else { worker(); }
})
```

It's worth noting that **pitcher itself does not provide a Promise implementation**.  pitcher.Promise is merely an interface that conforms to the common standard.  

However, **pitcher will provide a Promise "as-is" unless it is cast as a pitcher.Promise**.  For example, consider the following

```typescript
class AppModule {
  providesDatabaseConnection():Promise<DBConnection> {
    return database.establishConnection();
  }
 
 providesWorker(databaseConnection:Promise<DBConnection>) {
    return () => { 
      databaseConnection.then((connection) => {
        connection.doSql("BLAH BLAH BLAH");
      });
    };
  }
}
```

There is a convenience method `pitcher.promised` which simply performs this cast for you.

## Asynchronous Collection Providers

Collection Providers can also be asynchronous.  In this case, they should return a `pitcher.Promise<Thing[]>` rather than `pitcher.Promise<Thing>[]`.