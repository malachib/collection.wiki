# Fact.Extensions.Services

## ServiceContext

It's important to have discrete ServiceContext objects because progress is reported through them.  For example, a ServiceManager managing 3 discrete services would want to be the "main reporter" of progress