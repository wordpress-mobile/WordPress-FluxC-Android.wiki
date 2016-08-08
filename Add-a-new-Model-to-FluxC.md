# Add a new Model to FluxC

* Create a new class in `org.wordpress.android.fluxc.model`, this new class should implements `Identifiable`, minimum Model sample:
```java
@Table
public class TestModel implements Identifiable {
    @PrimaryKey
    @Column private int mId;

    // Post format attributes
    @Column private String mName;

    public int getId() {
        return mId;
    }

    public void setId(int id) {
        mId = id;
    }

    public String getName() {
        return mName;
    }

    public void setName(String name) {
        mName = name;
    }
}
```

* Edit the `WellSqlConfig` class, and add the new model class to the `TABLES` array.

* If you add any test, make sure the WellSqlConfig is used in the test setup or create the new table yourself.
