The default map key serializer is StdKeySerializer, and it simply does this.

String keyStr = (value.getClass() == String.class) ? ((String) value) : value.toString();
jgen.writeFieldName(keyStr); [src](http://stackoverflow.com/questions/6574636/serializing-mapdate-string-with-jackson)

If I have a class with a Map that uses an enum as a key, and I want to customize the value of the serialization of the key, below is a way to do it:

```java
class ClassWithMap {
   // I want to customize FooType serialization 
   Map<FooType, String> someMap;
}


```java
public enum FooType {
    @JsonProperty("aa_foo")
    AA,
    @JsonProperty("a_foo")
    A,
    @JsonProperty("b_foo")
    B,
    @JsonProperty("c_foo")
    C,
    @JsonProperty("d_foo")
    D,
    @JsonProperty("e_foo")
    E,
    @JsonProperty("hr_foo")
    HR,
    @JsonProperty("cash_reserve_ratio")
    CASH;

    @Override
    public String toString() {
        try {
            return this.getClass().getField(this.name()).getAnnotation(JsonProperty.class).value();
        } catch (NoSuchFieldException e) {
            throw new IllegalArgumentException("Error with toString() for: " + this.name());
        }
    }
}
```