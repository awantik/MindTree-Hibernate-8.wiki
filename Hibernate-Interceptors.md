###Introduction
* An object passes through different stages in life cycle. - save(), load(), update(), merge()
* Interceptor interface provides methods which can be called at different stage to perform different tasks.
* These methods are callbacks from session to application, allowing application to inspect and/or manipulate properties of a persistent object before it is saved, updated, deleted or loaded.

###Steps to add Interceptors
* Created an Interceptor class by extending EmptyInterceptor
* Implement the functions wherever you want to tap & read object's information.
* And, when creating session factory, call setInterceptor() and pass Interceptor class object.

###Interceptors using Annotation
* @PrePersist	Executed before the entity manager persist operation is actually executed or cascaded. This call is synchronous with the persist operation.
* @PreRemove	Executed before the entity manager remove operation is actually executed or cascaded. This call is synchronous with the remove operation.
* @PostPersist	Executed after the entity manager persist operation is actually executed or cascaded. This call is invoked after the database INSERT is executed.
* @PostRemove	Executed after the entity manager remove operation is actually executed or cascaded. This call is synchronous with the remove operation.
* @PreUpdate	Executed before the database UPDATE operation.
* @PostUpdate	Executed after the database UPDATE operation.
* @PostLoad	Executed after an entity has been loaded into the current persistence context or an entity has been refreshed.
* Annotate the class for which you want to add interceptor with this

    @EntityListeners(value = {Interceptor.class})


