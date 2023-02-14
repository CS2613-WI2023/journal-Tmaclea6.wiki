## My experience in java script:
I have been working with Javascript and a similar language based off it called Aura for the past 3 years on coop. Besides this I have used java script to create several projects both personal and for other courses in my BCS degree. Saftey finder is a map application that sorts and displays the locations of safety equipment on the UNB campus:
![image](https://user-images.githubusercontent.com/60271478/218856485-01ad7a6e-54e7-4137-a968-c1bb541777c2.png)

Plangame is a day planner app that works like a board game where you create the tiles to land on and can move the piece of your choice around the board as you complete the tasks: 
![image](https://user-images.githubusercontent.com/60271478/218852850-b81eec7e-a140-4fa7-98d5-275a6d892ec5.png)

I will expand on and use both of these as examples in the following sections.

## Syntax and semantics:
Javascript is a scripting language who's syntax is very similar to java with less strict semantics like the semicolon is functionally optional, general data typing: let and var which can store data dynamically and no need for boilerplate classes or a driver necessarily for quick code operations. Javascript can be written in the top level of a .js file and it will run as a script with node where java requires a class and main method. java script runtimes like react allow for creating and rendering reactive HTML components with a JS backend in browser. this allows for fast and easy reuse of components and can create stunning dynamic webpages and applications. In react many components can be displayed dynamically by mapping an array as the returned value; specific functionality can be assigned to each inside the brackets as follows:  {[...Array(#components).keys()].map((#components, i) => {return (react component i) } you can see an example of this in use with text areas on my personal day planning website: [tylermaclean.ca](www.tylermaclean.ca) it is also used to display the equipment markers on my other project website both of which have a Javascript frontend.

## Data Structures and Libraries:
Data structures in JS are simple to understand and implement. The most common I have encountered professionally is the json object denoted in JS by {} an example of a json object is the data I collected for the UNBsafetyfinder app which uses a json object to store location data collected from campus: 
![image](https://user-images.githubusercontent.com/60271478/218858627-baf5788a-b467-48fb-b9f2-579fcc01a253.png)

this file is very easily parsed in JS and each parameter of the object is accessed in code with dot notation or key notation as follows: json['key'] this makes it simple to dynamically access different parts of the json data programmatically instead of with hard coded dot notation. 

Safety finder also makes use of several libraries and packages managed by node.js:
firstly there is pidgeion maps, a open source map tool that allows us to place the markers it also uses react useState to create a stateful application. this is useful for populating the markers as previously described.

## Supported Paradigms:
Javascript supports functional, object-oriented, procedural, and prototypal programming. Either making use of the Class key word to designate an object or by coding the procedures function by function or making use of the advantages of each java script is a language for many applications. Javascript also allows for asynchronous code execution with the async keyword which makes it exceptional for web applications using promises for API response. To make an asynchronous call we set a variable equal to await asyncronousFunction(); inside a funciton designated as async, this is the simplest way but it can be expanded on with a promise and response framework by creating an empty promise and filling its .then(), .complete() and other functions to specify actions on the promise at any point into its asynchronous execution.      

## Under the Hood:

Javascript is a High-Level language in that many basic operations are included in the standard library for you and it is memory-managed and garbage collected. Javascripts automatic garbage collection means the developer can spend more time creating responsive software instead of fiddling with memory leaks and heap allocation. Additionally Javascript is just in time compiled which means it is converted to low level machine code for very high performance in browser.    
 
### References:
https://www.w3schools.com/js/js_class_inheritance.asp

https://stackoverflow.com/questions/12812757/how-to-instantiate-a-javascript-class-in-another-js-file

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes

https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Introducing

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/length

https://programmingwithswift.com/run-async-await-in-parallel-with-javascript/

https://www.sitepoint.com/delay-sleep-pause-wait/

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function

https://eloquentjavascript.net/ 

https://www.w3schools.com/js/js_object_definition.asp

https://www.w3schools.com/js/js_class_intro.asp

https://javascript.info/async-await

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function

https://www.makeuseof.com/node-js-javascript-pause-execution/

https://nodejs.dev/en/learn/reading-files-with-nodejs/

https://zetcode.com/javascript/jest

https://www.w3schools.com/jsref/jsref_includes.asp


