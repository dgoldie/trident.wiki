## Description
Directory is a storage interface for user identity.
Provide storage adapters so user can choose.

### Storage adapters 
* initially, in memory (ETS)
* db: postgres, mnesia, riak ?
* LDAP ([erlang ldap library](http://erlang.org/doc/man/eldap.html)

## Operations
* concepts/modules: registration, users, identity
* find user (login) from webapp
  success: send request to auth (add session)
  failure: reject
* add user (sign up) from webapp


 

