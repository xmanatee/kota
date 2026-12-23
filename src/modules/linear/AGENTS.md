# Linear Module

- Uses Linear's official GraphQL API (`https://api.linear.app/graphql`); no npm dependencies.
- Cache state changes only after Linear acknowledges the mutation; unsupported
  task fields fail explicitly.
- Issue state names in config must match exactly the workflow state names in Linear.
