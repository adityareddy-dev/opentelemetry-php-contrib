### Breaking changes

- The server span is named after the method and the route, such as `GET /article/{id}`, instead of the method alone.
  When the application passes a request to `Server::run()`, a matched route also replaces a name the application gave
  that span. Update queries and dashboards that match the old name.

### Fixed

- `http.route` is also set when the application calls `Server::run()` without a request, as the CakePHP skeleton does.
