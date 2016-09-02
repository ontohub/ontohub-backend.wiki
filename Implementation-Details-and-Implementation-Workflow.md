# Ontohub-Backend

## Models
All models of Ontohub are defined in the [ontohub-models](https://github.com/ontohub/ontohub-models) Rails engine.
The corresponding specs, fixtures and factories are located in the `spec` directory of that repository.

### When Models Change
Every time the models gem changes, we need to update the reference to the desired commit in the Gemfile of [ontohub-backend](https://github.com/ontohub/ontohub-backend) and `bundle update ontohub_models`.

### Migrations
This Rails engine enables sharing of the database migrations, such that they don't have to be copied to the app that uses the engine.
To run the migrations for the host app, execute `rails db:migrate` as usual.

### Creating a new model
To create a new model with a generator, you can just run, for example,
```
rails g model Repository name:string slug:string description:text created_at:datetime updated_at:datetime
```
which creates a Sequel model (without any plugins), a factory and a spec file.