# Setting up the development environment

## Clone repositories

The following repositories are needed:

- [ontohub-backend](https://github.com/ontohub/ontohub-backend)
- [ontohub-frontend](https://github.com/ontohub/ontohub-frontend)
- [ontohub-models](https://github.com/ontohub/ontohub-models)
- [ontohub-git-shell](https://github.com/ontohub/ontohub-git-shell)
- [hets-rabbitmq-wrapper](https://github.com/ontohub/hets-rabbitmq-wrapper)
- [hets-ontohub-adapter](https://github.com/ontohub/hets-ontohub-adapter)

## Initialise repositories

To use the local repository of the `ontohub-models` gem, run the following command:

```
bundle config local.ontohub-models <path to the ontohub-models repository>
```

In each repository (**except `ontohub-frontend`**) run the following command to install all the dependencies:

```
bundle install
```