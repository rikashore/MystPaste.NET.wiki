## Overview ##

The different enpoints for the PasteMyst API have been split into different clients, namely:

- The Data client
- The Time client
- The Paste client
- The User client

### Data Client ###

The data client allows you to access data related to programming languages.

##### Getting a language by name #####

```cs
// Get information about javascript
var languageByName = await myst.Data.GetLanguageByNameAsync("javascript");

// Write the editor mode of javascript.
Console.WriteLine($"The editor mode of javascript is {laanguageByName.Mode}");
```

##### Getting a language by extension #####

```cs
// Get information about C# through its extension 'cs'
// Note: you do not need to add the leading '.' for extensions
var languageByExtension = await myst.Data.GetLanguageByExtensionAsync("cs")

/// Write the Hex code representing this language
Console.WriteLine($"The color representing C# is {languageByExtension.HexColor}");
```

Both methods return the same model.
Look at the models section to get more info about the Language model.

### Time Client ####

The time client allows you to get when a paste will expire

##### Getting the expiration date of a paste #####

```cs
// Pass in the id of the paste and when it expires. 
//It will return a timestamp object which contains the unix timestamp of when the paste expires.
var expirationInfo = await myst.Time.GetExpiresWhenTimestamp(123456789, ExpiresIn.OneDay);

Console.WriteLine(expirationInfo.ExpirationDate);
```

### User Client ###

The user client allows you to get information about users.

##### Get a user #####

```cs
// Pass the username of the user to get
var user = await myst.User.GetUserAsync("shift-eleven");

Console.WriteLine($"{user.Username} ({user.Id})");
```

Look at the User model in the Models section to see what all you can access

##### Check if a user exists #####

Check if a user exists by their username

```cs
bool userExists = await myst.User.CheckIfUserExistsAsync("username");
```

##### Get the currently authenticated user #####

```cs
var currentUser = await myst.User.GetAuthenticatedUserAsync();

// Write the amount of stars this user has
Console.WriteLine(currentUser.Stars.Count);
```

This method uses the auth token passed to the `MystPasteClient`, you can alternatively pass a separate auth token in. 

```cs
var currentUser = await myst.User.GetAuthenticatedUserAsync("<AUTH TOKEN>");

// Write the amount of stars this user has
Console.WriteLine(currentUser.Stars.Count);
```

Keep in mind that if you use this method without setting an auth token in the client or passing one to the method, an exception will be thrown

Look at the CurrentUser model in the Models section to see what all you can access

##### Get the currently authenticated user's posts #####

```cs
var pasteIds = await myst.User.GetAuthenticatedUserPastesAsync();

// pasteIds is a list of strings representing the ids of the paste.
Console.WriteLine(string.Join(' ', pasteIds));
```

This method uses the auth token passed to the `MystPasteClient`, you can alternatively pass a separate auth token in. 

```cs
var pasteIds = await myst.User.GetAuthenticatedUserPastesAsync("<AUTH TOKEN>");

// pasteIds is a list of strings representing the ids of the paste.
Console.WriteLine(string.Join(' ', pasteIds));
```

Keep in mind that if you use this method without setting an auth token in the client or passing one to the method, an exception will be thrown

### Paste Client ###

The paste client allows you to get information relating to pastes and other stuff

##### Get a paste #####

```cs
// Allows us to get public pastes.
// This gets one of my public pastes.
var paste = await myst.Paste.GetPasteAsync("542hebu9");

Console.WriteLine(paste.Title);
```

##### Get a private paste #####

This allows you to get private pastes off the authenticated account

```cs
var paste = await myst.Paste.GetAuthenticatedPasteAsync("<PASTE ID>");

Console.WriteLine(paste2.Title);
```

This method uses the auth token passed to the `MystPasteClient`, you can alternatively pass a separate auth token in.

```cs
var paste = await myst.Paste.GetAuthenticatedPasteAsync("<PASTE ID>", "<AUTH TOKEN HERE>");
```

Keep in mind that if you use this method without setting an auth token in the client or passing one to the method, an exception will be thrown

##### Poste a paste #####

Posting a paste is a two step process

First, create a `PasteFormBuilder`

```cs
var pfb = new PasteFormBuilder()
    .WithTitle("Nice")
    .WithPasties(new Pasty
    {
        Title = "Test",
        Code = "Console.WriteLine(\"Hello MystPaste\")",
        Language = "C#"
    })
    .Build();
```

Then posting it

```cs
await myst.Paste.PostAsync(pfb);
```

Posting also returns the new created post object.

##### Editing a paste #####
You can only edit pastes on the authenticated account

First turn a paste into an editable form

```cs
// Get a paste and turn it into an editable form.
// The auth token is optional if the paste is public.
var editablePaste = await myst.Paste.GetPasteAsync("<PASTE ID>", "<AUTH TOKEN>");
var form = editablePaste.CreateEditForm();
```

Then edit the values

```cs
form.Title += "Hello";
form.Tags = new List<string> { "test", "c#" };
```

Then edit it

```cs
await myst.Paste.EditPostAsync("<PASTE ID>", form, "<AUTH TOKEN>");
```

Keep in mind that auth is required to edit a post

Editing returns the newly edited post as well

##### Delete a paste #####

You can only delete pastes on the authenticated account.

```cs
await myst.Paste.DeletePostAsync("<PASTE ID>", "<AUTH TOKEN>");
```

Auth is required to delete a post