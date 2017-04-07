SWAN consists of a Frontend (written in JavaScript) and 
a Backend (written in Java).

## Frontend
The Frontend is what the end user sees in their web browser. It is mainly
responsible for displaying information and receiving user input. The Frontend
uses JavaScript with the [AngularJS framework](https://angularjs.org/).

The frontend makes HTTP requests to the server to get the information it needs.
The requests look like this:
```javascript
/**
  * Load project from database by project id.
 */
$rootScope.loadProjectById = function (id) {
    const url = "swan/project/byId/" + id;
    var httpProject = $http.get(url).success(function (response) {
        $rootScope.currProj = JSOG.parse(JSON.stringify(response)).project;
    }).error(function (response) {
        $rootScope.checkResponseStatusCode(response.status);
    });
    return httpProject;
};
```
(/src/main/webapp/controllers/rootController.js)

The frontend code is located at /src/main/webapp/ in the SWAN directory structure.

## Backend
The information requested by the frontend is provided via
[RESTful services](https://en.wikipedia.org/wiki/Representational_state_transfer):

```java
@GET
@Path("/byId/{projId}")
@Produces({MediaType.APPLICATION_JSON})
public Response getProjectById(@PathParam("projId") Long projId) {
    try {
        LoginUtil.check(usersDAO.checkLogin(getSessionID()));
        Project proj = (Project) projectDAO.find(projId, false);

        return Response.ok(mapper.writerWithView(View.ProjectsForUser.class)
            .withRootName("project")
            .writeValueAsString(proj))
            .build();
    } ...
}
```
(/src/main/java/de/unisaarland/swan/rest/services/v1/ProjectFacadeREST.java)

The next step in the chain is the [data access layer](https://en.wikipedia.org/wiki/Data_access_layer), which uses [data access objects](https://en.wikipedia.org/wiki/Data_access_object) (DAOs) to fetch the necessary data:
```java
public Entity find(Object id, boolean optional) {
    Entity result = em.find(entityClass, id);
    if (result == null && !optional) {
        throw new NoResultException("AbstractDAO: Could not find " + entityClass.getCanonicalName());
    } else {
        return result;
    }
}
```
(/src/main/java/de/unisaarland/swan/dao/BaseEntityDAO.java)

Finally, the data access layer builds on top of the [Java Persistence API](https://en.wikipedia.org/wiki/Java_Persistence_API), which models
the entities within SWAN and stores them in a database. The database entries can then be accessed by [JPQL queries](https://en.wikipedia.org/wiki/Java_Persistence_Query_Language) such as this:
```java
@NamedQuery(
    name = Project.QUERY_FIND_ALL_PROJECT_NAMES,
    query = "SELECT p.name " +
            "FROM Project p"
)
```
(/src/main/java/de/unisaarland/swan/entities/Project.java)

The backend code is located at /src/main/java/de/unisaarland/.