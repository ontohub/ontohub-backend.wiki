There are quite a lot places to make adjustments when the API is changed.
The following list covers them.
Use it as a check list whenever you touch the API.

1. Change Database schema [[ontohub-models/db/migrate](https://github.com/ontohub/ontohub-models/tree/master/db/migrate)].
1. Implement a model [[ontohub-models/app/models](https://github.com/ontohub/ontohub-models/tree/master/app/models)].
1. Change/add routes [[ontohub-backend/config/routes.rb](https://github.com/ontohub/ontohub-backend/blob/master/config/routes.rb)].
1. Implement a controller [[ontohub-backend/app/controllers/v2](https://github.com/ontohub/ontohub-backend/tree/master/app/controllers/v2)].
1. Implement a serializer [[ontohub-backend/app/serializers/v2](https://github.com/ontohub/ontohub-backend/tree/master/app/serializers/v2)].
1. Change/add JSON-schema [[ontohub-backend/spec/support/api/v2/schemas](https://github.com/ontohub/ontohub-backend/tree/master/spec/support/api/v2/schemas)].
1. Implement controller specs [[ontohub-backend/spec/controllers/v2](https://github.com/ontohub/ontohub-backend/tree/master/spec/controllers/v2)].
1. Add API documentation [[ontohub-backend/doc/api](https://github.com/ontohub/ontohub-backend/tree/master/doc/api)].
1. Implement the API in the frontend with Mirage [[ontohub-frontend/mirage/config.js](https://github.com/ontohub/ontohub-frontend/blob/master/mirage/config.js)].