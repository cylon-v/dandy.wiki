Dependency Injection (DI) is a heart of Silicon web-application. Every Silicon action can utilize known variables/entities 
in the application. In example:

when you have:

```
    GET /auth/posts/$id (show_post)
```

you can easily use request parameter:

```ruby
class ShowPost
  def initialize(id)
    @id = id
  end
  
  def call
    # somehow extract a post using @id
  end
end
```   

Every action returns a result that automatically registers in the container and can be used in further actions:

```
    GET     /auth/posts/$id (load_post, show_post)
```

```ruby
class ShowPost
  def initialize(load_post_result)
    @post = load_post_result
  end
  # ...
end
```  

You can customize the name of action result:

```ruby
class LoadPost
  #...
  def result_name
    'post'
  end 
end
```

and use:

```ruby
class ShowPost
  def initialize(post)
    @post = post
  end
  
  # ...
end
```

In order to support another types by DI you need to adjust the configuration `silicon.yml`:

```
path:
  dependencies:
    - actions # default location
    - services/injectable # additional dependencies location
```

### Objects lifetime
As mentioned before, dependency injection is a heart of Silicon. And as you probably noticed we register dependencies 
for every new request. In order to avoid leaking the memory for request-specific objects Silicon uses Hypo::Scope lifetime 
style for registered objects. Every time when request is ending the dependencies remove from the container. 

BTW, using Hypo::Scope and it's `finalize` method definition you can implement 
[Unit of Work](https://martinfowler.com/eaaCatalog/unitOfWork.html) pattern. 

```ruby
class DbSession
  include Hypo::Scope
  
  def initialize
    @transaction = Transaction.new
  end

  def finalize
    # unexpected behavior handling is in :catch section implementation
    @transaction.commit      
  end
end
```