# Basics
Dependency Injection (DI) is a heart of Dandy web-application. Every Dandy action can utilize known variables/entities 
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

It's better to use exact name of returned result in the routing definition:
/post/$id ->
  GET -> post@load_post -> show_post

and use it:

```ruby
class ShowPost
  def initialize(post)
    @post = post
  end
  
  # ...
end
```

In order to support another types by DI you need to adjust the configuration `dandy.yml`:

```
path:
  dependencies:
    - actions # default location
    - services/injectable # additional dependencies location
```

# Dandy Request Context
As described above you can inject request parameters directly to an action.
Also you can access other request values like query parameters, form data, etc.

`dandy_params` - is a params of the request like `user/1/post/12` represented as Ruby hash. Usage example:
```ruby
class LoadPost
 def initialize(post_repo, dandy_params)
   @dandy_params = dandy_params
   @post_repo = post_repo
 end 
 
 def call
   @post_repo.get_by_id(@dandy_params[:id])
 end
end
```

`dandy_data` - is a JSON-object sent from client in request body and represented as Ruby hash. Usage example:
```ruby
class UpdatePost
 def initialize(post, dandy_data)
   @post = post
   @dandy_data = dandy_data
 end 
 
 def call
   @post.update(@dandy_data)
 end
end
```


`dandy_query` - is a query of the request like `?user_id=1&post_id=12` represented as Ruby hash.  
`dandy_files` - is an array of files extracted multipart data.

# Objects Lifetime
As mentioned before, dependency injection is a heart of Dandy. And as you probably noticed we register dependencies 
for every new request. In order to avoid leaking the memory for request-specific objects Dandy uses Hypo::Scope lifetime 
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