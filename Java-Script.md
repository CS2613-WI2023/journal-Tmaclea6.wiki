## My experience in java script:
I have been working with Javascript and a similar language based off it called Aura for the past 3 years on coop. Besides this I have used java script to create several projects both personal and for other courses in my BCS degree. Saftey finder is a map application that sorts and displays the locations of safety equipment on the UNB campus:
![image](https://user-images.githubusercontent.com/60271478/218856485-01ad7a6e-54e7-4137-a968-c1bb541777c2.png)

Plangame is a day planner app that works like a board game where you create the tiles to land on and can move the piece of your choice around the board as you complete the tasks: 
![image](https://user-images.githubusercontent.com/60271478/218852850-b81eec7e-a140-4fa7-98d5-275a6d892ec5.png)

I will expand on and use both of these as examples in the following sections.

## Syntax and semantics:
Javascript is a scripting language who's syntax is very similar to java with less strict semantics like the semicolon is functionally optional, general data typing: let and var which can store data dynamically and no need for boilerplate classes or a driver necessarily for quick code operations. Javascript can be written in the top level of a .js file and it will run as a script with node where java requires a class and main method. java script runtimes like react allow for creating and rendering reactive HTML components with a JS backend in browser. this allows for fast and easy reuse of components and can create stunning dynamic webpages and applications. In react many components can be displayed dynamically by mapping an array as the returned value; specific functionality can be assigned to each inside the brackets as follows:  {[...Array(#components).keys()].map((#components, i) => {return<react component i>} you can see an example of this in use with text areas on my personal day planning website: [tylermaclean.ca](www.tylermaclean.ca) it is also used to display the equipment markers on my other project website both of which have a Javascript frontend.

## Data Structures and Libraries:
Data structures in JS are simple to understand and implement. The most common I have encountered professionally is the json object denoted in JS by {} an example of a json object is the data I collected for the UNBsafetyfinder app which uses a json object to store location data collected from campus: 
![image](https://user-images.githubusercontent.com/60271478/218858627-baf5788a-b467-48fb-b9f2-579fcc01a253.png)

this file is very easily parsed in JS and each parameter of the object is accessed in code with dot notation or key notation as follows: json['key'] this makes it simple to dynamically access different parts of the json data programmatically instead of with hard coded dot notation. 

Safety finder also makes use of several libraries and packages managed by node.js:
firstly there is pidgeion maps, a open source map tool that allows us to place the markers it also uses react useState to create a stateful application. this is useful for populating the markers as previously described.

## Supported Paradigms:
Python supports structured, object oriented and functional programming. It has a large standard library that encompass' a lot of required functionality for many tasks built in.  

## Under the Hood:
python is an interpreted scripting language but is very versatile. python manages memory with a private heap that is automatically garbage collected. 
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

