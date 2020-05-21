# Fact.Extensions.Services

## ServiceContext

It's important to have discrete ServiceContext objects because progress is reported through them.  For example, a ServiceManager managing 3 discrete services would want to be the "main reporter" of progress

Also, importantly, the ServiceContext has a 1:1 relationship with the service due to IServiceDescriptor as well

### Thoughts

Considering making ServiceContext an instance field rather than passed in on Startup/Shutdown.  In a pinch base service could even have an auto-ServiceContext creator based purely on IServiceProvider and otherwise defaults

This might also help with those scenarios where the IServiceDescriptor was hard to find

Thinking actually going the other direction, tracking `ServiceContext` in the `IServiceDescriptor` itself.  This would alleviate the need to fatten up constructor of `IService` classes