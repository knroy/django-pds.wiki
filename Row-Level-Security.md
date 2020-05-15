####  `CRUD :: INSERT`
<br>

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

**`BaseDocument`** contains all the row level security attributes (**given below**). By **`Row Level Security`**, it means, every single individual document in a collection will contain its own security attributes, by which we will ensure by whom a document in a collection can be read, updated, inserted and deleted based on user id's and roles.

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

We will get back to the explanation of requirements of these fields and use of these fields in a document. Let's get introduced with pre-defined models(documents) in `django-pds`. `django-pds` comes with some sophisticated pre-define documents:

```python
from django_pds.models import EntityDefaultPermissionSetting, UserRoleMap, UserReadableData
```

These pre-defined documents helps us to achieve `Row Level Security`. Why it's named `Row Level Security`? In a collection, we can imagine every single document as a Row. You can think of `Document Level Security` perhaps. 

How row level security is designed here in `django-pds`?

**To enable `Row Level Security` on a document, following conditions must be met:**

- The document should inherit (i.e document needs to be a subclass of) `BaseDocument` from `from django_pds.core.base import BaseDocument`
- There should be a document in `EntityDefaultPermissionSettings` collection containing the document name as `EntityName`
- There should be at least one document in `UserReadableDatas` collection specifying `Role` and `EntityName` which role from a particular document can read fields.
- Last, every single user created on this system, their one or multiple roles should have entry on `UserRoleMaps` collection.


***

##### Example of Achieving Row Level Security for `Patient` document:

***
Let's insert `EntityDefaultPermissionSettings` for the patient document:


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

So, when a user tries to insert a `Patient` data, before everything else, security permission settings will be checked. You can see there is a string `owner` in `IdsAllowedToRead, IdsAllowedToWrite, IdsAllowedToDelete` fields. It's going to be converted into a user id after insertion happens. If a user is neither a `doctor` nor an `admin` won't be able to insert a `Patient` information. Because, we specified `RolesAllowedToWrite` is only `doctor` and `admin`.
