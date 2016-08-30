# Setting up the development environment

## Clone repositories

The following repositories are needed:

- [ontohub-backend](https://github.com/ontohub/ontohub-backend)
- [ontohub-frontend](https://github.com/ontohub/ontohub-frontend)
- [ontohub-models](https://github.com/ontohub/ontohub-models)
- [ontohub-git-shell](https://github.com/ontohub/ontohub-git-shell)
- [hets-rabbitmq-wrapper](https://github.com/ontohub/hets-rabbitmq-wrapper)
- [hets-ontohub-adapter](https://github.com/ontohub/hets-ontohub-adapter)

## Initialize backend repositories

To use the local repository of the `ontohub-models` gem, run the following command:

```sh
bundle config local.ontohub-models <path to the ontohub-models repository>
```

In each repository (except `ontohub-frontend`), starting with `ontohub-models`, run the following command to install all the dependencies:

```sh
bundle install
```

## Initialize frontend repository

Run the following commands (Node.js must be installed) in the frontend repository:

```sh
mkdir "$HOME/.npm-packages"
echo 'NPM_PACKAGES="$HOME/.npm-packages"\nPATH="$PATH:$NPM_PACKAGES/bin"' >> ~/.bashrc # or ~/.zshrc
echo 'prefix=${HOME}/.npm-packages' >> ~/.npmrc
npm install -g ember-cli bower # installs the ember.js command line tool and bower
npm install # install npm dependencies
bower install # install bower dependencies
```