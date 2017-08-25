This section contains instructions for setting up development environment and running the repository locally.

## Linux

#1. some library installs needed:


    sudo apt-get install build-essential zlib1g-dev libpq-dev git sqlite3 libsqlite3-dev
    sudo apt-get install libffi-dev
    sudo apt-get install libreadline-dev
    sudo apt-get install curl


#2. rbenv installation
    git clone https://github.com/rbenv/rbenv.git ~/.rbenv
    cd ~/.rbenv && src/configure && make -C src
    echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc

    #Follow the instructions from this command:
    ~/.rbenv/bin/rbenv init
    #Probably need to do the following:
    echo 'eval "$(rbenv init -)"' >> ~/.bashrc

    #Restart shell terminal, after which the following should work:
    type rbenv

## Mac

#### Ruby on Rails

Install [rbenv](https://github.com/rbenv/rbenv) with `brew install rbenv` and ruby-build plugin
`brew install ruby-build`. (If you don't have [Homebrew](https://brew.sh/) installed, you can
install it with `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`.)
Add these lines into you `~/.bash_profile`:

    export PATH="$HOME/.rbenv/bin:$PATH"  
    eval "$(rbenv init -)"

Install Ruby with `rbenv install 2.3.1` and set your computer to use the version of Ruby with `rbenv global 2.3.1`.

Install Rails by running the following commands:

    echo 'gem: --no-ri --no-rdoc' >> ~/.gemrc
    gem install bundler
    gem install rspec
    gem install rake 
    rbenv rehash
    gem install rails -v 4.2.7
    rbenv rehash
    
Install needed Gems with `bundle install`.

#### Generating documentation

Install jsdoc

    npm install -g jsdoc
    
Run jsdoc from project root directory

    jsdoc -r app/javascript -d docs
    
Documentation can be found under docs directory

#### Running the app

We use [Yarn](https://yarnpkg.com/en/) for managing JS dependencies so you need to
install it first with `brew install yarn`.

Clone the repo with `git clone https://github.com/Mahtis/fysio2.git`. In the repository root run
 `bundle install` to install the needed Gems and `yarn install` for the needed JS dependencies.

Run database migrations with `rake db:migrate RAILS_ENV=development` and import test data with
`rake db:seed`.

Start Rails server with `rails s`. In another console window start Webpack with `./bin/webpack-dev-server --host 127.0.0.1`.

And voilà! Your local repo is running in `http://localhost:3000/`.

## Running tests

For testing the Rails backend we use rspec. `bundle exec rspec` runs all the tests under `spec` folder.

We use [Jest](https://facebook.github.io/jest/) and [Enzyme](http://airbnb.io/enzyme/) for testing Java Script. Tests 
are under `app/javascript/components/__tests__` and they can be run with `yarn test`. `yarn test:coverage`
creates test coverage reports for Java Script components in `coverage/Icov-report/index.html`


All tests are run in Travis CI.