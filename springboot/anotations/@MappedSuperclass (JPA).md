### @MappedSuperclass (JPA)
- `@MappedSuperclass` is used to share common persistent fields across multiple JPA entities.
- Fields defined in the parent class are mapped as columns in the child entity's database table.
- No separate database table is created for the parent class.
- Commonly used for `id`, `createdAt`, `updatedAt`, `createdBy`, and `updatedBy`.

**Example:**

```
@MappedSuperclass
public abstract class BaseEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private Instant createdAt;
    private Instant updatedAt;
}

@Entity
public class Application extends BaseEntity {
    private String applicationName;
}
```

**Remember:**

- `BaseEntity` → No separate table.
- `Application` → Contains its own columns plus inherited columns.
- <mark style="background: #FFB8EBA6;">Without @MappedSuperclass`, JPA does not automatically map the superclass fields into the child entity's table.</mark>
**Use case:** Avoid duplicating common fields across multiple entity classes.