By **`Row Level Security`**, it means, every single individual document in a collection will contain its own security attributes, Where we will ensure by whom a document in a collection can be read, updated, inserted and deleted based on user id's and user roles.

here are the fields below will contains in every row level secured document in a collection.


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


Let's get introduced with built-in models in django-pds.

django-pds comes with some sophisticated pre-define documents:

```python
from django_pds.models import Entity, EntityDefaultPermissionSetting, UserRoleMap, UserReadableData, Role
```

`Entity` document contains two different fields, `EntityName` and `EntityParentName`. To Ensure Row Level Security