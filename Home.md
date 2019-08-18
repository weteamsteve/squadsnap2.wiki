Welcome to the squadsnap2 wiki!

Referencing [https://www.digitalocean.com/community/tutorials/how-to-set-up-a-ruby-on-rails-project-with-a-react-frontend](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-ruby-on-rails-project-with-a-react-frontend) for starting this application with a Rails backend, React frontend.

# Creation

Created with 
`rails new rails_react_recipe -d=postgresql -T --webpack=react --skip-coffee`

* The `-d` flag specifies the preferred database engine, which in this case is PostgreSQL.
* The `-T` flag instructs Rails to skip the generation of test files, since you won’t be writing tests for the purposes of * this tutorial. This command is also suggested if you want to use a Ruby testing tool different from the one Rails provides.
* The `--webpack` instructs Rails to preconfigure for JavaScript with the webpack bundler, in this case specifically for a React application.
* The `--skip-coffee` asks Rails not to set up CoffeeScript, which is not needed for this tutorial.

# Database

The `database.yml` file found in `config/database.yml` contains database details like database name for different development environments. Rails specifies a database name for the different development environments by appending an underscore (_) followed by the environment name to your app’s name. You can always change any environment database name to whatever you prefer.

* `sudo -u postgres psql` (to login postgres)
* inside postgres `create role squadsnap2 with createdb login password '*********';` then exit. password is in ~/.bashrc
* rake db:create
* rake db:migrate
* rake db:seed

# Frontend

Installing front-end dependencies. package.json handles dependencies for the react application..
* `yarn add react-router-dom bootstrap jquery popper.js`

# The meat and potatoes

* `rails g controller Homepage index`
* update `config/routes.rb`


# Configure React as your Rails frontend

Step 5 in the [guide](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-ruby-on-rails-project-with-a-react-frontend)