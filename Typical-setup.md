Since you typically want to be able to use Web Anchor while developing, testing and also going live, you need to be able to configure it differently in these situations. What I present here is how I've been doing it. If you have better ideas on how to setup Web Anchor, please share!

# Developing
While developing, you don't want to make any api calls at all. This is where you need to be able to create a fake api. You can do this by just implementing your interface. Look at this.

```
[BaseLocation("posts")]
public interface ITypicodeApi
{
    [Get("")]
    Task<List<Post>> GetPosts();
}

public class FakeApi : ITypicodeApi
{
    public async Task<List<Post>> GetPosts()
    {
        return new List<Post>
        {
            new Post(){ UserId = 1, Id = 1, Title = "Title", Body = "Body"}
        };
    }
}
```