#MongoDB in SpringBoot
This page seeks to explain more or less the usage of MongoDB within SpringBoot. If you want, you can use this tutorial: https://spring.io/guides/gs/accessing-data-mongodb/ And check it for yourself. It has all the dependencies in Maven and in Gradle, so download those from there.

##Data mapper API
SpringBoot supports MongoDB by offering annotations to map entities and creating implementations on the background to offer querying mechanics. You need to setup the entities, the interface of the queries you'll be using, and applying that to a Controller from SpringBoot.

##Entities
You will need the entities to use within the application and which are going to be stored inside the database. You have to make a class including all the fields and at least one of them has to serve as an "id" field (we'll see how to mark those). If that id field remains empty, the database will assign a value for it on "create" operations.

This is an example:

	@Document(collection = "users")
	public class Customer {

	    @Id
	    public String id;

	    public String firstName;
	    public String lastName;

	    public Customer() {}

	    public Customer(String firstName, String lastName) {
        	this.firstName = firstName;
	        this.lastName = lastName;
	    }

	    //Setters and all...
	}

Let's explain, this is just a POJO (Plain-Old Java Object) The key is in the annotations:
 - "@Document(collection = "users")" tells MongoDB that, inside the database there's a collection called "users", and it should store the entries there.
 - "@Id" just tells SpringBoot this is gonna be the ID of the entity.

##Interface
To define a service you can use to perform basic CRUD operations on the database, you'll need an interface extending the `MongoRepository<T, K>` interface offered by SpringBoot:
 - T is the type of the class returned by queries, in this case, our entity, Customer.
 - K is the type of the ID attribute defined in our entity. In our case, we made ID be a String, so our interface has to do that.

Now, our interface inherits basic CRUD operations like `save(T)` to insert items. We need to define some query methods to obtain data. The methods have to be of this form:
 - "findBy<some parameter in the entity>"
    - Like `findByFirstName(String firstName)`

Be careful, sometimes you'll have an attribute that's usually written in all upper-case letters (like, for example, NIF of a person) Do not write a method like "findByNIF" because the framework won't know what attribute that belongs to. It's case-sensitive (I know, stupid)

Making methods like those, tells SpringBoot that our implementation will access the database, and search the database for an entity that has the attribute "firstName" equal to the parameter.

So we'll have this interface:

public interface CustomerRepository extends MongoRepository<Customer, String> {
    public Customer findByFirstName(String firstName);
    public List<Customer> findByLastName(String lastName);
}

SpringBoot actually creates a class that implements that interface. We don't have to create a class for that, and it works right out of the box. The framework will give us an actual implementation with those methods, as so:

##Result

	@Controller //Basic annotation for a page in SpringBoot
	@SpringBootApplication //Necessary for SpringBoot to recognize this class
	public class Main {

	    @Autowired
	    private CustomerRepository repository;

	    public static void main(String[] args) {
	        SpringApplication.run(Main.class, args);
	    }

	    @RequestMapping("/")
	    public String doThings(Model model) {
	        repository.save(new Customer("Alice", "Smith")); //New entry
	        repository.save(new Customer("Bob", "Smith"));
	
	        Customer cust = repository.findByFirstName("Alice"); //Our method in use
	        model.addAttribute("nombre", cust.getFirstName());
	        return "test";
	    }
	}

No class is needed, we just need to define the "CustomerRepository" attribute and set the annotation @Autowired. This will tell SpringBoot to wire that attribute to contain a class implementing our interface.

And that's all, that's a basic project you can use, just set up a Maven/Gradle project, download the dependencies and write those classes.

##Properties
In case you want MongoDB to operate under another configuration. Or if you're not using the default test database "test", you need to write configuration specifications. There's ways to do it with a .properties file, xml, etc. I'm gonna use a specific class, because for some reason defining the port in the .properties as 27017 caused an InvalidCastException when moving from the String "27017" to the integer form. Yes, it was an example.

Class: 

	@Configuration
	@Primary
	public class MyProperties extends MongoProperties {

	    public MyProperties() {
	        this.setDatabase("dataTest");
	    }
	}
Annotations:
 - @Configuration : indicates SpringBoot that this class contains configuration values
 - @Primary : there's a basic config file which contains the default configuration for port, url and the like hidden in the framework (which will likely be valid for you) Since this class is overriding that configuration and allowing you to add different parameters, you need to indicate that this is the main configuration repository

Search through the documentation should you need to add something else, but that example will work, or you can just use the basic database. NOTE: you only need to specify those parameters which are not default, like the database name.