### Not Logged In: 
* `/`
    * `Home`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/listings`
    * `ListingsIndex`

### Logged In: 
* `/users/:userId`
    * `Profile`
        * `SavedListingsIndex`
            * `SavedListingsItemIndex`
* `/listings`
    * `ListingsIndex`
* `/listings/new`
    * `NewPropertiesForm`
* `/listings/:propertyId`
    * `ShowProperty`
* `/listings/:propertyId/edit`
    * `EditProperty`


```
Root
└─── App
      └─── Navigation
      └─── Main
      └─── Foot
```
