Welcome to the advanced-test-setup wiki!

@Target({ElementType.TYPE, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Tag("UnitTest")
public @interface UnitTest
{
}


@Target({ElementType.TYPE, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Tag("IntegrationTest")
public @interface IntegrationTest
{
}


@IncludeTags("UnitTest")
@RunWith(JUnitPlatform.class)
@SelectPackages("com.hardwork.cheated")
public class EnterprisePaymentUnitTestSuite
{
}


@IncludeTags("IntegrationTest")
@RunWith(JUnitPlatform.class)
@SelectPackages("com.hardword.killed")
public class EnterprisePaymentIntegrationTestSuite
{
}


@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
@ExtendWith(SpringExtension.class)
@ActiveProfiles(value = "test")
@IntegrationTest
public class AbstractSpringIntegrationTest
{
  @ClassRule
  public static PostgreSQLContainer<TestContainerDBConfig> postgresSQLContainer = TestContainerDBConfig.getInstance();
}


public class TestContainerDBConfig extends PostgreSQLContainer<TestContainerDBConfig>
{

  private static final String IMAGE_VERSION = "postgres:11.1";
  private static TestContainerDBConfig container;

  private TestContainerDBConfig() {
    super(IMAGE_VERSION);
  }

  public static TestContainerDBConfig getInstance() {
    if (container == null) {
      container = new TestContainerDBConfig();
      container.start();
    }
    return container;
  }

  @Override
  public void start() {
    super.start();
    System.setProperty("DB_URL", container.getJdbcUrl());
    System.setProperty("DB_USERNAME", container.getUsername());
    System.setProperty("DB_PASSWORD", container.getPassword());
  }
}

spring-boot-2.2.2.release
  <!--    Test dependency-->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-test</artifactId>
      <exclusions>
        <exclusion>
          <groupId>org.junit.vintage</groupId>
          <artifactId>junit-vintage-engine</artifactId>
        </exclusion>
      </exclusions>
    </dependency>
    <!--    required only for running junit4 test suites-->
    <dependency>
      <groupId>org.junit.platform</groupId>
      <artifactId>junit-platform-runner</artifactId>
      <version>${junit-platform-runner.version}</version>
      <scope>test</scope>
    </dependency>

    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>${junit.version}</version>
      <scope>test</scope>
    </dependency>
    <!--    database for tests only-->
    <dependency>
      <groupId>org.testcontainers</groupId>
      <artifactId>postgresql</artifactId>
      <version>${testcontainer-postgresql.version}</version>
      <scope>test</scope>
    </dependency>