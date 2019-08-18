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
* Rails, with the help of the Webpacker gem, bundles all your JavaScript code into packs. These can be found in the packs directory at `app/javascript/packs`. You can link these packs in Rails views using the `javascript_pack_tag helper`, and you can link stylesheets imported into the packs using the `stylesheet_pack_tag` helper. To create an entry point to your React environment, you will add one of these packs to your application layout.
* Adding the JavaScript pack to your application’s header makes all your JavaScript code available and executes the code in your `Index.jsx` file on the page whenever you run the app. Along with the JavaScript pack, you also added a `meta viewport` tag to control the dimensions and scaling of pages on your application.
* In `/app/javascript/components/Home.jsx`, you imported React and also the `Link` component from React Router. The Link component creates a hyperlink to navigate from one page to another. You then created and exported a functional component containing some Markup language for your homepage, styled with Bootstrap classes.
* With your Home component in place, you will now set up routing using React Router. Create a routes directory in the app/javascript directory: `~/squadsnap2/app/javascript/routes`
* The routes directory will contain a few routes with their corresponding components. Whenever any specified route is loaded, it will render its corresponding component to the browser. In the routes directory, create an `Index.jsx` file.
* In this `Index.jsx` route file, you imported a couple of modules: the React module that allows us to use React, and the `BrowserRouter`, `Route`, and `Switch` modules from React Router, which together help us navigate from one route to another. Lastly, you imported your `Home` component, which will be rendered whenever a request matches the root (/) route. Whenever you want to add more pages to your application, all you need to do is declare a route in this file and match it to the component you want to render for that page.
* You have now successfully set up routing using React Router. For React to be aware of the available routes and use them, the routes have to be available at the entry point to the application. To achieve this, you will render your routes in a component that React will render in your entry file.
* Create an `App.jsx` file in the `app/javascript/components` directory.
* In the App.jsx file, you imported React and the route files you just created. You then exported a component that renders the routes within fragments. This component will be rendered at the entry point of the application, thereby making the routes available whenever the application is loaded.
* Now that you have your `App.jsx` set up, it's time to render it in your entry file. Open the entry `Index.jsx` file.
* In this code snippet, you imported React, the render method from ReactDOM, Bootstrap, jQuery, Popper.js, and your `App` component. Using ReactDOM's render method, you rendered your `App` component in a `div` element, which was appended to the body of the page. Whenever the application is loaded, React will render the content of the App component inside the `div` element on the page.
* Finally, add some CSS styles to your homepage. Open up your `application.css` in your `/app/assets/stylesheets` directory.
* This creates the framework for a hero image, or a large web banner on the front page of your website, that you will add later. Additionally, this styles the button that the user will use to enter the application.
* In this step, you configured your application so that it uses React as its frontend. In the next section, you will create models and controllers that will allow you to create, read, update, and delete recipes.

# Creating the Recipe Controller and Model

Step 6 in the [guide](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-ruby-on-rails-project-with-a-react-frontend)
Going to implement recipes first then convert it to squads afterwards.
* Now that you have set up a React frontend for your application, in this step you'll create a Recipe model and controller. The recipe model will represent the database table that will hold information about the user's recipes while the controller will receive and handle requests to create, read, update, or delete recipes. When a user requests a recipe, the recipe controller receives this request and passes it to the recipe model, which retrieves the requested data from the database. The model then returns the recipe data as a response to the controller. Finally, this information is displayed in the browser.
* `rails generate model Recipe name:string ingredients:text instruction:text image:string`
* `rails generate controller api/v1/Recipes index create show destroy -j=false -y=false --skip-template-engine --no-helper`
  * In this command, you created a Recipes controller in an `api/v1` directory with an `index`, `create`, `show`, and `destroy` action. The index action will handle fetching all your recipes, the create action will be responsible for creating new recipes, the show action will fetch a single recipe, and the destroy action will hold the logic for deleting a recipe.
  * You also passed some flags to make the controller more lightweight, including:
    * `-j=false` which instructs Rails to skip generating associated JavaScript files.
    * `-y=false` which instructs Rails to skip generating associated stylesheet files.
    * `--skip-template-engine` which instructs Rails to skip generating Rails view files, since React is handling your front-end needs.
    * `--no-helper`, which instructs Rails to skip generating a helper file for your controller.
* Next modify the route file. In this route file, you modified the HTTP verb of the `create` and `destroy` routes so that it can `post` and `delete` data. You also modified the routes for the `show` and `destroy` action by adding an `:id` parameter into the route. `:id` will hold the identification number of the recipe you want to read or delete.
* Next, add the logic for getting all recipes at once. Rails uses the `ActiveRecord` library to handle database-related tasks like this. ActiveRecord connects classes to relational database tables and provides a rich API for working with them. To get all recipes, you'll use ActiveRecord to query the recipes table and fetch all the recipes that exist in the database. Add the `/app/controllers/api/v1/recipes_controller.rb#index` code.
* In your `index` action, using the `all` method provided by ActiveRecord, you get all the recipes in your database. Using the order method, you order them in descending `order` by their created date. This way, you have the newest recipes first. Lastly, you send your list of recipes as a JSON response with `render`.
* Next, add the logic for creating new recipes. As with fetching all recipes, you'll rely on ActiveRecord to validate and save the provided recipe details.
* In the `create` action, you use ActiveRecord’s `create` method to create a new recipe. The `create` method has the ability to assign all controller parameters provided into the model at once. This makes it easy to create records, but also opens the possibility of malicious use. This can be prevented by using a feature provided by Rails known as [strong parameters](https://guides.rubyonrails.org/action_controller_overview.html#strong-parameters). This way, parameters can’t be assigned unless they’ve been whitelisted. In your code, you passed a `recipe_param`s parameter to the `create` method. The `recipe_params` is a `private` method where you whitelisted your controller parameters to prevent wrong or malicious content from getting into your database. In this case, you are permitting a `name`, `image`, `ingredients`, and `instruction` parameter for valid use of the `create` method.
* Your recipe controller can now read and create recipes. All that’s left is the logic for reading and deleting a single recipe.
* Summary
  * In the new lines of code, you created a private recipe method. The recipe method uses ActiveRecord’s `find` method to find a recipe whose `id` matches the `id` provided in the `params` and assigns it to an instance variable `@recipe`. In the `show` action, you checked if a recipe is returned by the `recipe` method and sent it as a JSON response, or sent an error if it was not.
  * In the `destroy` action, you did something similar using Ruby’s safe navigation operator `&.`, which avoids `nil` errors when calling a method. This let's you delete a recipe only if it exists, then send a message as a response.
  * In this step, you created a model and controller for your recipes. You’ve written all the logic needed to work with recipes on the backend. In the next section, you'll create components to view your recipes.

# Viewing Recipes (creating frontend for the model)

Step 7 in the [guide](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-ruby-on-rails-project-with-a-react-frontend)
* Create components for viewing recipes
* Create seeds in `/db/seeds.rb`
* The component to view all recipes will make a HTTP request to the `index` action in the `RecipesController` to get a list of all recipes. These recipes will then be displayed in cards on the page.
* Create `/app/javascript/components/Recipes.jsx`
* Inside the constructor, we are initializing a state object that holds the state of your recipes, which on initialization is an empty array (`[]`).
* Next, add a `componentDidMount` method in the Recipe class. The [componentDidMount](https://reactjs.org/docs/react-component.html#componentdidmount) method is a React lifecycle method that is called immediately after a component is mounted. In this lifecycle method, you will make a call to fetch all your recipes.
* In your `componentDidMount` method, you made an HTTP call to fetch all recipes using the [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API). If the response is successful, the application saves the array of recipes to the recipe state. If there’s an error, it will redirect the user to the homepage.
* Finally, add a render method in the `Recipe` class. The [render](https://reactjs.org/docs/react-component.html#render) method holds the React elements that will be evaluated and displayed on the browser page when a component is rendered. In this case, the `render` method will render cards of recipes from the component state.
* Now that you have created a component to display all the recipes, the next step is to create a route for it. Open the front-end route file located at `app/javascript/routes/Index.jsx`
* Now that you can view all the recipes that exist in your application, it's time to create a second component to view individual recipes. Create a `Recipe.jsx` file in the `app/javascript/components` directory.
* As with the Recipes component, import the React and Link modules by adding the correct lines. 
* Next create a `Recipe` class that extends `React.Component` class.
* Like with your `Recipes` component, in the constructor, you initialized a state object that holds the state of a recipe. You also bound an `addHtmlEntities` method to `this` so it can be accessible within the component. The `addHtmlEntities` method will be used to replace character entities with [HTML entities](https://www.w3schools.com/html/html_entities.asp) in the component.
* In order to find a particular recipe, your application needs the `id` of the recipe. This means your `Recipe` component expects an `id` `param`. You can access this via the `props` passed into the component.
* Next, add a `componentDidMount` method where you will access the `id` `param` from the `match` key of the `props` object. Once you get the `id`, you will then make an HTTP request to fetch the recipe.
* In the `componentDidMount` method, using [object destructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment#Object_destructuring), you get the `id` `param` from the `props` object, then using the Fetch API, you make a HTTP request to fetch the recipe that owns the `id` and save it to the component state using the `setState` method. If the recipe does not exist, the app redirects the user to the recipes page.
* Now add the `addHtmlEntities` method, which takes a string and replaces all escaped opening and closing brackets with their HTML entities. This will help us convert whatever escaped character was saved in your recipe instruction.
* Finally, add a `render` method that gets the recipe from the state and renders it on the page
* In this `render` method, you split your comma separated ingredients into an array and mapped over it, creating a list of ingredients. If there are no ingredients, the app displays a message that says **No ingredients available**. It also displays the recipe image as a hero image, adds a delete recipe button next to the recipe instruction, and adds a button that links back to the recipes page.