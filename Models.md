## Overview ##

Here is a listing of the models and their accessible properties.

### User ###

The user represents any user on PasteMyst

| Property          |          Description                      | Type   |
|-------------------|-------------------------------------------|--------|
|  Id               | The Id of the user                        | string |
|  Username         | The user's username                       | string |
|  AvatarUrl        | The url for the avatar of this user       | string |
|  DefaultLanguage  | The default language of the user          | string |
|  HasPublicProfile | Whether the user has public profile       | bool   |
|  SupporterLength  | How long the user has been a supporter    | int    |
|  IsContributor    | If the user is a contributor to PasteMyst | bool   |
|  IsSupporter      | Whether the user is a supporter           | bool   |


### Authenticated User ###

The Authenticated user extends the User model and contains the following extra properties

| Property          |          Description                      | Type                           |
|-------------------|-------------------------------------------|--------------------------------|
|  Stars            | A list of paste IDs this user has starred | List\<string>                  |
|  ServiceIds       | User IDs of the user's services           | IDictionary\<string, string>   |

### Language ###

Represents info about a programming language

| Property          |          Description                          | Type                           |
|-------------------|-----------------------------------------------|--------------------------------|
|  Extensions       | The extensions used by this language          | List\<string>                  |
|  Aliases          | The aliases of this language                  | List\<string>                  |
|  Name             | The name of the language                      | string                         |
|  HexColor         | HexColor representing the language            | string                         |
|  Mode             | The editor mode to be used                    | string                         |
|  Mimes            | List of mimes used by the language            | List\<string>                  |

Note: The HexColor has a default value of '#ffffff' when the language has no color

### Timestamp ###

Represents a unix timestamp for when a paste expires

| Property          |          Description                        | Type   |
|-------------------|---------------------------------------------|--------|
|  ExpirationDate   | The unix timestamp when a paste will expire | ulong  |

### Paste ###

| Property          |          Description                          | Type                           |
|-------------------|-----------------------------------------------|--------------------------------|
|  Id               | The ID of the paste                           | string                         |
|  OwnerId          | The ID of the owner of this paste             | string                         |
|  Title            | The title of the paste                        | string                         |
|  CreatedAt        | Unix timestamp for when the paste was created | ulong                          |
|  ExpiresIn        | Unix timestamp when the paste will expire     | string                         |
|  DeletesAt        | Unix timestamp for when the paste will delete | ulong                          |
|  Stars            | The amount of stars this paste has            | ulong                          |
|  IsPrivate        | Whether the paste is private                  | bool                           |
|  IsPublic         | Whether the paste is public                   | bool                           |
|  Encrypted        | Whether the paste is Encrypted                | bool                           |
|  Tags             | The tags of this post                         | List\<string>                  |
|  Pasties          | A list of the pasties of this paste           | List\<Pasty>                   |
|  Edits            | A list of the edits of this paste             | List\<Edit>                    |
|  Url              | The PasteMyst URL of this post                | string                         |

### Pasty ###

| Property          |          Description                          | Type                           |
|-------------------|-----------------------------------------------|--------------------------------|
|  Id               | The ID of the pasty                           | string                         |
|  Language         | The language of this paste                    | string                         |
|  Title            | The title of the pasty                        | string                         |
|  Code             | The code inside this pasty                    | string                         |

### Edit ###

| Property          |          Description                          | Type                           |
|-------------------|-----------------------------------------------|--------------------------------|
|  Id               | The ID of the paste which was edited          | string                         |
|  EditId           | The ID of this edit                           | string                         |
|  EditType         | The type of edit that took place              | EditType                       |
|  Metadata         | Metadata for the edit                         | List\<string>                  |
|  EditContent      | The before and after content of this paste    | string                         |
|  EditedAt         | Unix timestamp for when the paste was edited  | ulong                          |

