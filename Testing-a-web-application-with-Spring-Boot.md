#Introduction
As we are using the Spring Boot framework we must be able to develop test taking adventage of all the resurces that spring can give us, that is why we are going to use two main tools:
* WebClient
* MockMvc

#WebClient
This class simulates a user using our web interface and interacts with the diferent html object encapsulating them into different classes that are all provided in the following package:
`import com.gargoylesoftware.htmlunit.WebClient;`

Let's provide a simple example in order to understand it easily:
<body>

    <div class="container">
        <form id="Datos" class="form-signin" method="post" action="/user" modelAttribute="User">
          <h2>Login</h2>
            <input id="name" name="name" type="text" class="form-control" placeholder="Name" />
            <input name="password" type="password" class="form-control" placeholder="Password" />
                <button id="Enter" name="Enter" type="submit" value="enter" class="btn btn-block btn-primary btn-lg">Enter </button>
                <button type="submit" formaction="/register" class="btn btn-block btn-success btn-lg">Register </button>
        </form>

    </div>

As you can see, this html represent a fraction of a simple login page in html. Let's see how can we make use of the mentioned package in order to simmulate how the user interacts with it:

		HtmlPage createMsgFromPage = webClient.getPage("http://localhost:8080/"); //1
		HtmlForm form = createMsgFromPage.getHtmlElementById("Datos"); //2
		HtmlTextInput summaryInput= createMsgFromPage.getHtmlElementById("name"); //3
		summaryInput.setValueAttribute("Pepe"); //4
		HtmlButton submit = form.getOneHtmlElementByAttribute("button", "type", "submit"); //5
                HtmlPage newMessagePage = submit.click(); //6
		
		assertTrue(newMessagePage.getUrl().toString().endsWith("/info")); //7
		String hola= newMessagePage.getElementById("Hola").getTextContent(); //8
		assertTrue(hola.equals("Hola Pepe")); //9


First things first: 
1-> We create an HtmlPage object that represents the html page that is ging to be return after we request the page by url making use of the webClient object.

2-> We find an element from all the page that corresponds with the Id "Datos". In this case we know in advance it is an form.

3-> Now we take the text input element indise the form by its id.

4-> We interact with the input element and write in there the "Pepe" String.

5-> Taking the submit button from the form element looking inside of it indicating the element name (the **Exact name** of the element not the attribute name of it) some attribute of it and the choosen attribute value. If more than one element fits this values, the first one is returned.

6-> We now simulate a click from the user in the button previously taken a new html page produced from compleating the form.

From this poin on is where the real testing starts, let's suppose the response is an html page as simple as a paragraph returning an `"Hola "+ name of the user wrote earlier` then:

7-> We check that the end of the url is the correct one.

8-> We find the paragraph element with that id (it is the one containing the mentioned string).

9-> And finally, we check that the message in that paragraph it is displayed as we wanted.

## Conclusions and observations
* **It is quite simple to follow** as we can simulate what we would do inside the web application resulting in more intuitive testing.
* **It can end up beeing a real nightmare**: If the steps to take from the simulated user are quite complex or long you can end up having millions of objects that you used once to acess to other object, so i really recommend encadenate the methods obtaining the html elements that we really want to manage.
* **Be carefull with testing**: The Spring Boot application needs to be deployed, so the test will fail if it is not. This causes problems to test with travis for example when you commit.
* **Check that the methods mapping the urls are from a @Controller class** otherwise if it is a @RestControler the return page won't be html.


#MockMvc
This class simulates lots of html request to a selected URI and we can check the json content and some preconditions on the response encadenating methods.
All the resources needed to use testing with this class are inside the package `import org.springframework.test.web.servlet.*`

As always, let's give a simple example in order to undertand how it works:

		User prueba= new User("Pepe", "holaApellidos", "hola@hola", "NoMeSeMiPassword");
		
		mockMvc.perform(post("/user")//1
				.param("name", "Pepe") //The needed parameter for the form. //2
				.param("password", "NoMeSeMiPassword")) //3
                                .andDo(print()) //4
				.andExpect(MockMvcResultMatchers.status().isOk()) //5
				.andExpect(jsonPath("$.firstName",is(prueba.firstName))); //6


We are in the same case as in the html in the previous point (WebClient) and as we know, a form it is a POST http request and it has two parameters the name and password, but less explain it more deeply:

1-> We make a POST http request to the base URI (frecuently http://localhost:8080 for us) and adding /user at the end of it.

2 & 3-> As we know a POST http request needs some parameters, and looking at the http we have two: name and password, that is why we give it as a parameter to the post request.

From here on the request is sent now we can:

4-> We can check with a user-firendly print some information about the response of the request we made with `andDo(print())`, it is a great way to check the status of the response or if something went wrong.

5-> The `anExpect(...)` it is where the real testing starts, we usually put inside of it what are called `MockMvcResultMatchers` and there are lots of them. In this line we check if the response has the ok code(200) meaning that everything corresponding to the http protocol went fine.

6-> Another `anExpect(...)` in this case making use of `jsonPath("$.firstName",is(prueba.firstName)` and as you can see it is easy to guess what it does: it checks that, given a Json path the value that it gets it equal to whats insie the is method. We don't have to use `is(...)` always, there are others ways to play weith this checks.


## Conclusions and Observations
* **It is a great way to test when something is wrong with the http protocol**: we can get lots of information about the response with the `andDo(print())` method.
* **It works even if the application is not deployed** so it can be easily used with travis for instance.
* **There are lots of combinations of checks we can use** and can be found on the internet.
* **Great in order to deal with JSON format responses** we are able to use xpaths too as checks.

# Some interesting links
* [Some examples of MockMvc with .andExpect(...)](http://www.programcreek.com/java-api-examples/index.php?api=org.springframework.test.web.server.MockMvc)
* [htmlUnit (WebClient) Examples and more information](http://htmlunit.sourceforge.net/gettingStarted.html)
