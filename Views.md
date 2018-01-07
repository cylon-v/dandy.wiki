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
