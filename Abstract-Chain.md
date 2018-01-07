![Silicon Architecture](https://user-images.githubusercontent.com/4575064/34541424-2b7b6c24-f0e9-11e7-8023-abc0df48c9c4.png)

Model-View-Controller (MVC) now is a sign of bad taste. Everybody who built more or less serious production
web-application know that controllers become to be fat. Splitting controllers by context can a bit improve
the situation but it's a visual trick, it still looks like:

```ruby
class UserController
  def index
    # ... 
  end
  
  def show
    # ... 
  end

  def update
    # ... 
  end

  # ...  
end
```  

It roughly violates one of main OOP rules - [Single Responsibility Principle](). Somebody can say "controller is only intended
to control the process of request handling", but it's too large responsibility. Actually it's responsible for creating,
updating and deleting models, showing views, services invocation and so on. And it's an ideal picture. Usual situation is
when domain code is located in controllers.
Silicon replaces regular controllers with a chain of atomic actions. It doesn't protect you to use bad practices but
allows to easily separate \[controller-\]actions. Every action is a simple brick:

```ruby
class ShowUsers
  def call
    # ...
  end
end

class UpdateUser
  def call
    # ...
  end
end
```

A route can represent much more complicated logic containing several steps. For that purpose Silicon provides an ability
to chain actions:

```
    -> update_user -> notify_admin -> log_action
```

Every of enumerated above actions are classes respond to method "call". More details about chains construction are  
described below.


## Views
By default Silicon handles only JSON requests using [JBuilder](https://github.com/rails/jbuilder) engine. But you can extend a number of engines using
method `add_view_builder` in your `app.rb`:

```ruby
class App < Silicon::App
 def initialize
    super

    add_view_builder(MyHtmlViewBuilder, 'html')
  end
end
```

View templates are located in `views` directory; you can change default location in `silicon.yml`:
```
path:
  views: custom/views/location
```

In view template you can use any objects registered in the container. In example, you have a chain:

```
    GET /posts/$id
    -> load_user -> load_post -> load_comments -> :respond <- show_post
```

and it's implementation in Ruby:

```ruby
class LoadPost
  def initialize(id)
    @id = id
  end
    
  def call
    # Not a real ORM, just for the demo.
    # Posts.find(id)
  end
    
  def result_name
    'post'
  end
end

class LoadComments
  def initialize(id)
    @id = id
  end
    
  def call
    # Not a real ORM, just for the demo.
    # Comments.where(post: post)
  end
    
  def result_name
    # as you probably noticed this annoying action can be replaced 
    # with a convention in your own base class for application actions. 
    # Also instead of this declaration you can still use default name 
    # for actions like 'load_comments_result'.
  
    'comments'
  end
end
```

Draw the view:

```ruby
json.post do
  json.title @post.title
  # ...
  
  json.comments @comments do |comment|
    json.message comment.message
    # ...
  end
end
```
