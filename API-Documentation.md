## Repository API

The Ontohub JSON API adheres to the [jsonapi.org](http://jsonapi.org/) spec. For more details regarding input or return format of the API, please consult the spec.

### Fetching all repositories

- **Path**: `GET /repositories`
- **Supported query parameters**: None
- **Returned data**: List of [Repository data objects](https://github.com/ontohub/ontohub-backend/blob/master/spec/support/api/v2/schemas/repository_data_object.json)
- **Included relationships**: None

### Retrieving a single repository

- **Path**: `GET /repositories/:slug`
- **Supported query parameters**: None
- **Returned data**: [Repository data object](https://github.com/ontohub/ontohub-backend/blob/master/spec/support/api/v2/schemas/repository_data_object.json)
- **Included relationships**: None

### Create a repository

- **Path**: `POST /repositories`
- **Supported query parameters**: None
- **Permitted POST data params**:
  - `description`
  - `name`
- **Returned data**: [Repository data object](https://github.com/ontohub/ontohub-backend/blob/master/spec/support/api/v2/schemas/repository_data_object.json)
- **Included relationships**: None

### Update a repository

- **Path**: `PATCH /repositories/:slug`
- **Supported query parameters**: None
- **Permitted PATCH data params**:
  - `description`
  - `name`
- **Returned data**: [Repository data object](https://github.com/ontohub/ontohub-backend/blob/master/spec/support/api/v2/schemas/repository_data_object.json)
- **Included relationships**: None

### Delete a repository

- **Path**: `DELETE /repositories/:slug`
- **Supported query parameters**: None
- **Returned data**: None