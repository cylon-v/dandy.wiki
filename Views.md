By default Dandy handles only JSON requests using [JBuilder](https://github.com/rails/jbuilder) engine. But you can extend a number of engines using
method `add_view_builder` in your `app.rb`:

```ruby
class App < Dandy::App
 def initialize
    super

    add_view_builder(MyHtmlViewBuilder, 'html')
  end
end
```

View templates are located in `views` directory; you can change default location in `dandy.yml`:
```
path:
  views: custom/views/location
```

In view template you can use any objects registered in the container. In example, you have a chain:

```
    GET /posts/$id
    -> load_user -> post@load_post -> comments@load_comments -> :respond <- show_post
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
end

class LoadComments
  def initialize(id)
    @id = id
  end
    
  def call
    # Not a real ORM, just for the demo.
    # Comments.where(post: post)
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
