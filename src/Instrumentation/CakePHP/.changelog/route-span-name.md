### Breaking changes

- The server span is named after the method and the route, such as `GET /article/{id}`, instead of the method alone.
  A name the application gives that span itself is replaced when a route matched. Update queries and dashboards that
  match the old name.

### Fixed

- `http.route` is also set when the application calls `Server::run()` without a request, as the CakePHP skeleton does.
