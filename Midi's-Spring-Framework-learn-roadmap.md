1. Learn Spring sample webapp - petclinic, based on java annotation configuration.
2. Copy and create Shipment
3. Copy and create Zone/Location
 
3.1 Add checkbox for boolean flag fields
```
<form:checkbox path="trackInventory"/>
```

the equivalent html
```
```
3.2 Add selection options of enterprise for zone creation
```
<petclinic:selectField label="Enterprise" name="enterprise" size="2" names="{enterprises}"/>
```
4. Learn Spring MVC showcase to solve enterprise saving while zone creation(Formatter).