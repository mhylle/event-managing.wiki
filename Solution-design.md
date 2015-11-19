The overall design of the application is to be as modular/pluggable as possible. 

So what does this actually mean?

First of all it means that everything must be designed as modules that can be replaced by another implementation. So while an event uses the users it is imperative that it does not know anything about the implementation of a user.

For instance for the security part it should be possible to implement a new security module and then use that instead. This also enables us to make use of existing third party login providers, such as google/facebook or twitter.