First things first.

Let's say you want to call the `posts` method on [this web api](http://jsonplaceholder.typicode.com/).

It looks lite it returns a list of `posts`. So you need to define a class that looks like a `post`.

```csharp
public class Post
{
    public int UserId { get; set; }
    public int Id { get; set; }
    public string Title { get; set; }
    public string Body { get; set; }
}
```

You'll also need an interface describing the api you're going to call.

```csharp
public interface ITypicodeApi 
{
    [Get("posts")]
    Task<List<Post>> GetPosts();
}
```

Internet is asynchronous. That is why we return a `Task` of `List<Post>`.

Now. This interface is used by WebAnchor to generate a HTTP Request. How? 

Like this.

```csharp

// Create the api. Supply host protocol and domain to tell WebAnchor where this api is located.
var api = Api.For<ITypicodeApi>("http://jsonplaceholder.typicode.com");

// And call it
var posts = api.GetPosts().Result;

// -> HTTP GET http://jsonplaceholder.typicode.com/posts
```

That's nice and all, but how then, would you ask the api for a single `post`, given it's `id`? 

Well, you could use the possibility to substitute parts of your url, with the value of a parameter.

Add another method signature to your `ITypicodeApi` interface.

```csharp

    [Get("post/{id}")]
    Task<Post> GetPost(int id);

```

The part of the `GetAttribute` parameter that says `{id}` will be replaced with the value of a method parameter with a matching name. How great? Very great.

```csharp

var post = api.GetPost(5).Result;

// -> HTTP GET http://jsonplaceholder.typicode.com/post/5
```

Cool. Method parameters can also be used to generate query string parameters. Take a look at how we modify the `GetPosts` signature we created earlier.

```csharp
    [Get("posts")]
    Task<List<Post>> GetPosts(int? userId = null);
```

```csharp
var posts = api.GetPosts(2).Result;

// -> HTTP GET http://jsonplaceholder.typicode.com/posts?userId=2
```

Any method parameter that cannot be found as an part of the url enclosed whit `{}`, is translated to a query string parameter.