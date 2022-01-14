### ```HTML```

* ```GET``` ```StaticPagesController#root```

### ```API```

```users```
* ```GET``` ```api/users/:id```
* ```POST``` ```api/users```
* ```DELETE``` ```api/users/:id```

```session```
* ```POST``` ```api/session```
* ```DELETE``` ```api/session```

```servers```
* ```GET``` ```api/servers```
* ```GET``` ```api/servers/:id```
* ```POST``` ```api/servers```
* ```PATCH``` ```api/servers/:id```
* ```DELETE``` ```api/servers/:id```

```channels```
* ```GET``` ```api/servers/:server_id/channels```
* ```GET``` ```api/channels/:id```
* ```POST``` ```api/channels```
* ```PATCH``` ```api/channels/:id```
* ```DELETE``` ```api/channels/:id```

```messages```
* ```GET``` ```api/channels/:channel_id/messages```
* ```GET``` 
* ```POST``` ```api/messages```
* ```PATCH``` ```api/messages/:id```
* ```DELETE``` ```api/messages/:id```