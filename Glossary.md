### RED5 TERMS & CONCEPTS TO KNOW

##### SCOPE: 

A scope in Red5 is a like a context. Every resource that exists in Red5 such as Streams, Connections, 
SharedObjects etc exist within a given scope. Broadly speaking,  a scope can be global or application specific. A global scope i the top most level in Red5 whereas applications are child scopes within that global scope.

An application further may contain sub-scopes. An example would be, the logical segregation of an application space into multiple chat rooms. So technically each scope shares resources and lifecycle from its parent scope.