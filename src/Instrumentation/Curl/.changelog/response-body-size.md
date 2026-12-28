### Fixed

- Record `size_download` (downloaded payload bytes) as integer `http.response.body.size` instead of float `http.response.header.content_length`.
  Response header attributes are only captured when response header capture is configured.
