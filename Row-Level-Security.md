let's start with defining a document schema `Patient`:

```python
from mongoengine import *
from django_pds.core.base import BaseDocument


class Patient(BaseDocument):
    name = StringField(required=True, max_length=80)
    age = IntField(min_value=0, required=True)
    contact = StringField(required=True, max_length=15)
```

**how about, controlling who can read, insert, delete and update a `Patient` record, although the read query coming from frontend?**

`BaseDocument` contains all the row level security attributes (**given below**). By **`Row Level Security`**, it means, every single individual document in a collection will contain its own security attributes, Where we will ensure by whom a document in a collection can be read, updated, inserted and deleted based on user id's and roles.

```python
IdsAllowedToRead = ListField(StringField(max_length=36), default=[])
IdsAllowedToWrite = ListField(StringField(max_length=36), default=[])
IdsAllowedToUpdate = ListField(StringField(max_length=36), default=[])
IdsAllowedToDelete = ListField(StringField(max_length=36), default=[])

RolesAllowedToRead = ListField(StringField(max_length=36), default=[])
RolesAllowedToWrite = ListField(StringField(max_length=36), default=[])
RolesAllowedToUpdate = ListField(StringField(max_length=36), default=[])
RolesAllowedToDelete = ListField(StringField(max_length=36), default=[])
```

We will get back to the explanation of requirements of these fields and use of these fields in a document

First of all, Let's get introduced with built-in models in django-pds.

django-pds comes with some sophisticated pre-define documents:

```python
from django_pds.models import EntityDefaultPermissionSetting, UserRoleMap, UserReadableData, Role
```

`EntityDefaultPermissionSetting` document contains `EntityName` and all the row level security attributes `IdsAllowedToRead, IdsAllowedToWrite, ....`. 
Here `EntityName` is the name of a Document. So, let's create a document for `EntityDefaultPermissionSetting`


so, as `Patient` is a subclass of `BaseDocument`, it inherits all the row level secured attributes.


```json
{
    "_id" : "7da1cebe-5c04-47bd-a3df-d68b5fdf34bf", 
    "EntityName" : "Patient", 
    "IdsAllowedToRead" : ["owner"], 
    "IdsAllowedToWrite" : ["owner"], 
    "IdsAllowedToUpdate" : ["owner"], 
    "IdsAllowedToDelete" : [], 
    "RolesAllowedToWrite" : ["doctor", "admin"],
    "RolesAllowedToRead" : [], 
    "RolesAllowedToUpdate" : [], 
    "RolesAllowedToDelete" : []
}
```

