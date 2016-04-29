- OneToMany
```
public class Zone extends YFSEntity {

	@OneToMany(cascade = CascadeType.ALL, mappedBy="zone")
	private Set<Location> locations;

```

- ManyToOne
```
public class Location extends YFSEntity {
	
	@ManyToOne
	@JoinColumn(name = "zone_id")
	private Zone zone;

```