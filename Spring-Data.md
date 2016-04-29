- org.springframework.data.repository.Repository 
```
Central repository marker interface. Captures the domain type to manage as well as the domain type's id type. General purpose is to hold type information as well as being able to discover interfaces that extend this one during classpath scanning for easy Spring bean creation.

Domain repositories extending this interface can selectively expose CRUD methods by simply declaring methods of the same signature as those declared in CrudRepository.

Type Parameters:
<T> the domain type the repository manages
<ID> the type of the id of the entity the repository manages
Author:
Oliver Gierke
See Also:
CrudRepository
```

- org.springframework.data.jpa.repository.Query
```
Annotation to declare finder queries directly on repository methods.
```
- org.springframework.data.repository.query.Param
```
Annotation to bind let method parameters be bound to a query via a named parameter.
```
e.g.
```
package com.midi.samples.petclinic.repository.springdatajpa;

import java.util.Collection;

import org.springframework.dao.DataAccessException;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.Repository;
import org.springframework.data.repository.query.Param;

import com.midi.samples.petclinic.model.CommonCode;
import com.midi.samples.petclinic.repository.CommonCodeRep;

public interface SDCommonCodeRep extends CommonCodeRep, Repository<CommonCode, Integer>{

	@Override
	@Query("SELECT commonCode from CommonCode cc WHERE cc.codeType = :codeType ")
	Collection<CommonCode> findByCodeType(@Param("codeType") String codeType) throws DataAccessException;

}
```