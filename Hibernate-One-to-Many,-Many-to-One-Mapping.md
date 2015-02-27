### References
http://docs.jboss.org/hibernate/orm/4.3/manual/en-US/html/ch07.html
http://stackoverflow.com/questions/10499871/what-does-a-relationship-owner-mean-in-hibernate

In Hibernate, the owner is the entity which sets the foreign key in the database on flushing. (See below)

**Example 7.21. Bidirectional one to many with many to one side as association owner**
```java
@Entity
public class Troop {
    @OneToMany(mappedBy="troop")
    public Set<Soldier> getSoldiers() {
    ...
}

@Entity
public class Soldier {
    @ManyToOne
    @JoinColumn(name="troop_fk")
    public Troop getTroop() {
    ...
}           
```

**Example 7.22. Bidirectional association with one to many side as owner**

```java
@Entity
public class Troop {
    @OneToMany
    @JoinColumn(name="troop_fk") //we need to duplicate the physical information
    public Set<Soldier> getSoldiers() {
    ...
}

@Entity
public class Soldier {
    @ManyToOne
    @JoinColumn(name="troop_fk", insertable=false, updatable=false)
    public Troop getTroop() {
    ...
}
```

**The following demonstrates the difference of setting the owner on either side:**
```java
Troop t = new Troop();
t.getSoldiers().add(soldier);
session.SaveOrUpdate(t);
session.Flush();
```

without cascading:
```throws references transient instances```

with cascading and owner = troop
```
INSERT INTO troops (id, ...) VALUES (1, ...)
INSERT INTO soldiers (..., troop_fk) VALUES (..., NULL)
UPDATE soldiers SET troop_fk=1    <- troop sets its key
```
with cascading and owner = soldier
```
INSERT INTO troops (id, ...) VALUES (1, ...)
INSERT INTO soldiers (..., troop_fk) VALUES (..., 1) <- soldier saves the reference
```