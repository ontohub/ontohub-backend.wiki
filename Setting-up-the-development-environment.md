## Clone repositories

The following repositories are needed:

- [ontohub-backend](https://github.com/ontohub/ontohub-backend)
- [ontohub-frontend](https://github.com/ontohub/ontohub-frontend)
- [ontohub-models](https://github.com/ontohub/ontohub-models)
- [ontohub-git-shell](https://github.com/ontohub/ontohub-git-shell)
- [hets-rabbitmq-wrapper](https://github.com/ontohub/hets-rabbitmq-wrapper)
- [hets-ontohub-adapter](https://github.com/ontohub/hets-ontohub-adapter)

## Set up the development dependencies
* *macOS only*: Install **Homebrew** according to the "Install Homebrew" section at [http://brew.sh](http://brew.sh/).
* Install **Ruby**:
  * Install **rbenv** according to the [rbenv homepage](https://github.com/rbenv/rbenv#installation).
    We recommend installing it by the [Basic GitHub Checkout](https://github.com/rbenv/rbenv#basic-github-checkout) because you can handle rbenv plugins more easily.
    This allows you to have several independent ruby versions installed in your home directory.
  * Install **ruby-build** according to the [ruby-build homepage](https://github.com/rbenv/ruby-build#installation).
    We recommend installing it [as an rbenv plugin](https://github.com/rbenv/ruby-build#installing-as-an-rbenv-plugin-recommended).
    This allows you to build ruby versions with rbenv.
  * Install **rbenv-bundler** according to the [rbenv-bundler homepage](https://github.com/carsomyr/rbenv-bundler).
    This is an rbenv plugin that allows you to omit the `bundle exec` part of a command for projects handled by bundler.
  * Install **ruby** by running `rbenv install $(cat .ruby-version)` in the directory of a ruby-based project (e.g. in [ontohub-backend](https://github.com/ontohub/ontohub-backend)).
  * Install **bundler**: `gem install bundler`.
  * Install **[rubocop](https://github.com/bbatsov/rubocop)** linter: `gem install rubocop`.
  * Install **[scss-lint](https://github.com/brigade/scss-lint)** linter: `gem install scss_lint`.
    This one is actually used in the frontend development, but it is a ruby gem.
* Install frontend dependencies (Javascript):
  * Install **[Yarn package manager](https://yarnpkg.com/en/docs/install)**
  * Now would be the time, if you [want to change yarn's global install directory](#configure-the-global-yarn-package-directory).
  * Install **[ESLint](http://eslint.org) linter**: `yarn global add eslint`.
  * Install **[Ember-CLI](https://www.npmjs.com/package/ember-cli)**: `yarn global add ember-cli`.
  * Install **[Bower package manager](https://www.npmjs.com/package/bower)**: `yarn global add bower`.

* Install **PostgreSQL** and create the databases:
  * Installation
    * *macOS*:
      Run `brew install postgresql` to install it.
      Then, run `brew services start postgresql` to start it with every boot.
      You can disable starting it with every boot with `brew services stop postgresql`.
    * *Arch Linux*: `sudo pacman -Sy postgresql`.
      To put it in autostart, run `sudo systemctl enable postgresql`.
      To remove it from autostart, run `sudo systemctl disable postgresql`.
    * *Ubuntu Linux*: `sudo apt-get install postgresql`.
  * Initialize the database directory with `initdb /usr/local/var/postgres -E utf8`.
  * Create the database user that is used by Ontohub with `createuser -d -w -s postgres`.
  * Create the development database by running `rails db:create && rails db:migrate` in the [ontohub-backend](https://github.com/ontohub/ontohub-backend) project directory.
    This database is shared among the different projects.
  * Create the test databases by running `RAILS_ENV=test rails db:create && RAILS_ENV=test rails db:migrate` in each directory of the projects
    * [ontohub-backend](https://github.com/ontohub/ontohub-backend)
    * [ontohub-models](https://github.com/ontohub/ontohub-models)
    * [hets-ontohub-adapter](https://github.com/ontohub/hets-ontohub-adapter)
* Install **RabbitMQ** and plugins:
  * RabbitMQ
    * *macOS only*:
      Run `brew install rabbitmq`.
      To start rabbitmq with every boot, run `brew services start rabbitmq`.
      To disable autostart, run `brew services stop rabbitmq`.
      If you want to run in manually in the foreground, run `rabbitmq-server`.
    * *Arch Linux*: `sudo pacman -Sy rabbitmq`.
      To put it in autostart, run `sudo systemctl enable rabbitmq`.
      To remove it from autostart, run `sudo systemctl disable rabbitmq`.
    * *Ubuntu Linux*: `sudo apt-get install rabbitmq-server`
  * Enable the plugin `rabbitmq_recent_history_exchange`:
    * *macOS*: `/usr/local/opt/rabbitmq/sbin/rabbitmq-plugins enable rabbitmq_recent_history_exchange`
    * *other systems*: `rabbitmq-plugins enable rabbitmq_recent_history_exchange`
* Install **phantomjs**. This is used for the frontend tests.
  * *macOS*: `brew install phantomjs`.
  * *Arch Linux*: `sudo pacman -Sy phantomjs`.
  * *Ubuntu Linux*: `sudo apt-get install phantomjs`.
* Install **Elasticsearch**:
  * *macOS*: `brew install elasticsearch`.
    To put it in autostart, run `brew services start elasticsearch`.
    To remove it from autostart, run `brew services stop elasticsearch`.
  * *Arch Linux*: `sudo pacman -Sy elasticsearch`.
    To put it in autostart, run `sudo systemctl enable elasticsearch`.
    To remove it from autostart, run `sudo systemctl disable elasticsearch`.
  * *Ubuntu Linux*: Install from APT repository as described on the [Elasticsearch installation page](https://www.elastic.co/guide/en/elasticsearch/reference/5.0/deb.html).
* Install **Hets**:
  * *macOS*: First, obtain the package repository with `brew tap spechub/hets` and then, install Hets with `brew install hets-desktop` (with GUI) or `brew install hets-server` (without GUI).
  * *Arch Linux*: Install `hets-desktop` (with GUI) or `hets-server` (without GUI) from the AUR.
  * *Ubuntu Linux*: Run `sudo apt-get install hets-desktop` (with GUI) or `sudo apt-get install hets-server` (without GUI).

## Initialize backend repository

To use the local repository of the `ontohub-models` gem, run the following command:

```sh
bundle config local.ontohub-models <path to the ontohub-models repository>
```

In each repository (except `ontohub-frontend`), starting with `ontohub-models`, run the following command to install all the dependencies:

```sh
bundle install
```

## Configure the global yarn package directory

By default, yarn uses the same directories, that npm uses. This usually means that root is required to install new packages. You can change the install path to e.g. `~/.npm-packages` by running the following commands:

```sh
mkdir "$HOME/.npm-packages"
echo 'NPM_PACKAGES="$HOME/.npm-packages"\nPATH="$PATH:$NPM_PACKAGES/bin"' >> ~/.bashrc # or ~/.zshrc
echo 'prefix=${HOME}/.npm-packages' >> ~/.npmrc
```

## Initialize frontend repository

Run the following commands (ember-cli, yarn and bower must be installed) in the frontend repository:

Restart your shell and run the following commands in the frontend repository directory:
```sh
yarn install --pure-lockfile # install build dependencies
bower install # install runtime dependencies
```

To start the frontend, run `ember serve`.