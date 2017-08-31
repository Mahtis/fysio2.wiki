This section contains instructions for setting up development environment and running the repository locally.

1. [Linux](#linux)

2. [Mac](#mac)

3. [Running tests](#running-tests)

4. [Generating documentation](#generating-documentation)

5. [Version controlling](#version-controlling)

6. [Deploying to Heroku](#deploying-to-heroku)

# Linux

#1. some library installs needed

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

#3. ruby-build

    git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
    rbenv install 2.3.1
    rbenv global 2.3.1
    #The following command should print something like: ~/.rbenv/shims/ruby
    which ruby


    #4. npm (https://gist.github.com/isaacs/579814#file-node-and-npm-in-30-seconds-sh)
    echo 'export PATH=$HOME/local/bin:$PATH' >> ~/.bashrc
    . ~/.bashrc
    mkdir ~/local
    mkdir ~/node-latest-install
    cd ~/node-latest-install
    curl http://nodejs.org/dist/node-latest.tar.gz | tar xz --strip-components=1
    ./configure --prefix=~/local
    make install # ok, fine, this step probably takes more than 30 seconds...
    curl -L https://www.npmjs.org/install.sh | sh

    #You should now be able to use the command: npm

#5. rails

    echo 'gem: --no-ri --no-rdoc' >> ~/.gemrc
    gem install bundler
    gem install rspec
    gem install rake 
    rbenv rehash
    gem install rails -v 5.1.1
    rbenv rehash

#6. setup local

    mkdir ~/Desktop/fysio2
    cd ~/Desktop/fysio2
    git init
    git pull https://github.com/Mahtis/fysio2

    #install yarn
    cd ~/Desktop/fysio2
    npm install -g yarn
    yarn

    #prepare rails
    cd ~/Desktop/fysio2
    bundle install
    yarn install

    rails db:migrate
    rails db:seed

    #add test users to database
    rails console
    User.create(name: 'user1', password: 'pass', role: 'user')
    User.create(name: 'user2', password: 'pass', role: 'admin')
    quit

    #you need to have a matching user in the database for github login
    rails console
    User.create(name: 'yourGithubUsername', password: ''”, role: 'admin')
    quit

#7. usage

    #download newest
    cd ~/Desktop/fysio2
    git pull https://github.com/Mahtis/fysio2
    rails db:migrate

    #start rails backend
    cd ~/Desktop/fysio2
    rails server -p 3000

    #a different command is required to make OAuth work locally. Keys are acquired from Github
    #go to github-> developer settings -> OAuth applications to create keys
    rails server -p 3000 GITHUB_KEY="x" GITHUB_SECRET="x"


    #start react frontend
    cd ~/Desktop/fysio2
    ./bin/webpack-dev-server --host 127.0.0.1

    #run tests
    cd ~/Desktop/fysio2
    yarn test

    #test manually
    http://localhost:3000/


# Mac

## Ruby on Rails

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

## Running the app

We use [Yarn](https://yarnpkg.com/en/) for managing JS dependencies so you need to
install it first with `brew install yarn`.

Clone the repo with `git clone https://github.com/Mahtis/fysio2.git`. In the repository root run
 `bundle install` to install the needed Gems and `yarn install` for the needed JS dependencies.

Run database migrations with `rake db:migrate RAILS_ENV=development` and import test data with
`rake db:seed`.

Start Rails server with `rails s`. In another console window start Webpack with `./bin/webpack-dev-server --host 127.0.0.1`.

And voilà! Your local repo is running in `http://localhost:3000/`.

# Running tests

For testing the Rails backend we use rspec. `bundle exec rspec` runs all the tests under `spec` folder. This also creates test coverage report in `coverage/index.html`

We use [Jest](https://facebook.github.io/jest/) and [Enzyme](http://airbnb.io/enzyme/) for testing Java Script. Tests 
are under `app/javascript/components/__tests__` and they can be run with `yarn test`. `yarn test:coverage`
creates test coverage reports for Java Script components in `coverage/Icov-report/index.html`

All tests are run in Travis CI when changes are pushed to Git.

# Generating documentation

Install jsdoc

    npm install -g jsdoc
    
Run jsdoc from project root directory

    jsdoc -r app/javascript -d docs
    
Documentation can be found under docs directory.

# Version controlling

Master branch is the production version of the software. Pushing changes directly to master is restricted. Pull requests can be accepted only if all tests pass, [Codeclimate](https://codeclimate.com) check passes and the code has been reviewed & approved by someone.

# Deploying to Heroku

The application has been developed to primarily be ran on Heroku. To deploy the application to Heroku is quite simple. Just create a new application at Heroku and add two buildpacks: heroku/nodejs and heroku/ruby. To get the Github authentication to work, you need to set `GITHUB_KEY` and `GITHUB_SECRET` config variables, by inserting the Github-provided `client_id` and `client_secret` to them, respectively. The deployment pipeline can be customised easily from the Heroku dasboard, as can the config variables.