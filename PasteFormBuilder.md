## Using the PasteFormBuilder ##

The `PasteFormBuilder` callows you to create a paste to be posted onto PasteMyst

A simple example can be found in the Clients page.

To create a paste simply create a new `PasteFormBuilder`

```cs
var pfb = new PasteFormBuilder();
```

#### WithTitle ####

Set the title of this paste

```cs
pfb.WithTitle("Testing, Hello Hello");
```

#### WithExpiresIn ####

Sets when the paste will expire 

```cs
pfb.WithExpiresIn(ExpiresIn.TwoDays);
```

#### WithIsPrivate ####

Sets whether the paste is private. Requires auth which can be set through the `WithAuth` method

```cs
pfb.WithIsPrivate(true);
```

#### WithIsPublic ####

Sets whether the paste is public. Requires auth which can be set through the `WithAuth` method

```cs
pfb.WithIsPublic(true);
```

#### WithTags ####

Sets the tags for this paste. Requires auth which can be set through the `WithAuth` method

```cs
pfb.WithTags(new List<string> {"a", "c#"});
```

```cs
pfb.WithTags("a", "c#");
```

#### WithPasties ####

Sets the pasties for this paste. Keep in mind you need to have at least one pasty object.

```cs
pfb.WithPasties(new List<Pasty> 
{
    new Pasty
    {
        Title = "Test",
        Code = "Console.WriteLine(\"Hello MystPaste\")",
        Language = "C#"
    }
});
```

```cs
pfb.WithPasties(new Pasty
    {
        Title = "Test",
        Code = "Console.WriteLine(\"Hello MystPaste\")",
        Language = "C#"
    });
```

#### WithAuth ####

Sets the authentication token for the user under which this paste will be posted

```cs
pfb.WithAuth("<AUTH TOKEN>");
```

Once you're done just call the `Build` method.

```cs
pfb.Build()
```

And send it

```cs
await myst.Paste.PostPasteAsync(pfb);
```

Posting also returns the newly created post object

```cs
var newPaste = await myst.Paste.PostPasteAsync(pfb);
```

### Full Example ###

```cs
var pfb = new PasteFormBuilder()
    .WithTitle("Test")
    .WithExpiresIn(ExpiresIn.OneMonth)
    .WithIsPrivate(true)
    .WithIsPublic(false)
    .WithTags("a", "testing")
    .WithPasties(new List<Pasty> 
    {
        new Pasty
        {
            Title = "Test",
            Code = "Console.WriteLine(\"Hello MystPaste\")",
            Language = "C#"
        }
    })
    .WithAuth("<AUTH TOKEN>")
    .Build();

var newPaste = await myst.Paste.PostPasteAsync(pfb);
```
