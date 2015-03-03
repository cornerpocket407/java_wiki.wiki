### References
http://stackoverflow.com/questions/8931342/what-does-relationship-owner-means-in-bidirectional-relationship
http://docs.jboss.org/hibernate/orm/4.3/manual/en-US/html/ch07.html

### Implementation One: The owner side is Choice

Question.java
```java
@OneToMany (mappedBy="question")
private Set choices = new HashSet();
```

Choice.java
```
@ManyToOne
@JoinColumn (name="QUESTION_ID")
private Question question;
```
### Implementation Two: The owner side is Question

Question.java
```
@OneToMany
@JoinColumn (name = "QUESTION_ID")
private Set choices = new HashSet();
```
Choice.java
```
@ManyToOne
@JoinColumn (name="QUESTION_ID", updatable = false, insertable = false)
private Question question;
```

Your first example is normal and correct bidirectional one-to-many/many-to-one mapping. Setting Question to Choice-attribute ("owning side") is enough to have relationship persisted. Entity graph in memory will be messed until other side of the relationship is read from database again. From the database point-of-view owner is the entity that is persisted to table that have foreign key column (same for bidirectional one-to-one).



**Reference:**
http://stackoverflow.com/questions/9108224/can-someone-please-explain-mappedby-in-hibernate
```
@OneToMany(fetch=FetchType.LAZY, cascade = {CascadeType.ALL}, mappedBy="airline")
public Set<AirlineFlight> getAirlineFlights() {
    return airlineFlights;
}
```
That tells Hibernate "Go look over on the bean property named 'airline' on the thing I have a collection of to find the configuration." The name in mappedBy is telling Hibernate where to find the configuration for the JoinColumn. (On the getAirline() method of AirlineFlight.)
