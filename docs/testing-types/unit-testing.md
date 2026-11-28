# Unit Testing

## Theory

A **unit test** verifies the smallest testable piece of a program — a method or
class — **in isolation** from its collaborators, which are replaced by
[test doubles](../theory/testing-fundamentals.md#test-doubles).

**Characteristics**

- Runs in milliseconds; thousands can run per commit.
- Never touches the filesystem, network, database, or Spring context.
- Failure localizes to exactly one unit — the cheapest diagnosis possible.
- Drives *design*: hard-to-unit-test code usually has too many responsibilities.

**Typical tools in Java**: JUnit 5 + Mockito + AssertJ.

## How unit tests work

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock UserRepository userRepository;         // stub + spy
    @Mock ExternalUserService externalUserService;
    @InjectMocks UserService userService;        // unit under test

    @Test
    void registerUser_rejectsDuplicateUsername() {
        // Arrange (stub)
        when(userRepository.existsByUsername("john")).thenReturn(true);

        // Act
        String result = userService.registerUser(dto("john"));

        // Assert
        assertEquals("Username already exists", result);
        verify(userRepository, never()).save(any());
    }
}
```

!!! note
    The snippet above is an *illustrative example* — this repo deliberately
    tests the service against a real H2 database in its component suite instead
    of mocking the repository. Both approaches are valid; see the trade-off note
    in [Component Testing](component-testing.md).

## In this repository

The repo has a thin classic unit-test layer alongside the BDD suites:

| Test | Type | Purpose |
|---|---|---|
| `JbehaveApplicationTests` | JUnit 5 `@SpringBootTest` | **Smoke of the context itself** — fails if any bean can't be wired. `contextLoads()` is the classic "does it boot?" test. |
| `VerifyStoryResourceTest` | JUnit 4 | Verifies `.story` files are on the test classpath — a meta-test protecting the test infrastructure. |

```java title="JbehaveApplicationTests.java"
@SpringBootTest
class JbehaveApplicationTests {

    @Test
    void contextLoads() {
    }
}
```

It looks like a test that does nothing — but `@SpringBootTest` boots the
**entire application context**, so it catches missing beans, bad
configuration, and broken autoconfiguration immediately.

## When to write a unit test (vs. a BDD scenario)

| Write a unit test when… | Write a BDD scenario when… |
|---|---|
| The behavior is an implementation detail (e.g., a calculation, a parser) | The behavior is visible to a user or stakeholder |
| You need to cover many edge cases of one method cheaply | You want acceptance criteria in business language |
| Fast pinpoint diagnosis matters most | Collaboration/living documentation matters most |

## Key takeaways

- Unit tests are the **base of the pyramid** — cheap, fast, numerous.
- All collaborators are doubled; only the unit under test is real.
- In this repo the pyramid intentionally leans toward
  [component tests](component-testing.md) — the unit layer stays minimal
  because H2 makes the *real* thing cheap enough.
