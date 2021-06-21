### Progressive Enhancement

Progressive Enhancement is a strategy in web design that puts emphasis on web content first. This strategy revolves around separating the presentation of semantics from the content. The main principle of Progressive Enhancement is by starting with a rock solid foundation that has all the core functionalities, and then adding enhancements on top of that to make the experience more pleasurable for users.
Using this strategy the core functionalities of an application will be accessible to all web browsers. 

To illustrate the concept of Progressive Enhancement lets look at the following pie:

<img width="800" height="400" src="https://user-images.githubusercontent.com/43675725/118884173-69b70600-b8f6-11eb-9d65-b7f06567b3cd.gif" >

In Progressive Enhancement the base of the pie would represent the HTML and its core functionalities, to make the experience for the user more pleasurable we implement CSS. This would be the second layer. The candles on the pie would represent Javascript to give the most pleasurable experience to the user.

An example of Progressive Enhancement in the browser would be the following. Let's say we have a form with a field input to specify how old you are.

```html

<input type="text" >

```

The core functionality of specifying how old you are works with only HTML. But we could make the experience more pleasurable with Javascript by creating a slider component to specify how old you are, and use the input text field as a fallback component for when Javascript doesn't work in the browser due to any circumstances.

## How I will be using Progressive Enhancement

**Job story**

_When I have downloaded the dating app, I want to register myself so I can start using the application._

I will be create a form for users to register. The core functionality for this job story is that users can register themselves. For the foundation I will be using HTML only to create a form where users can register. I will Progressively Enhance this form by adding pagination using Javascript. Next I will use Local Storage to store the answers of users. In case a user leaves the registering process, the answers will be stored and the user can begin where they left off. 

APA Sources: 

- Wikipedia contributors. (2021, 9 juni). Progressive enhancement. Wikipedia. Geraadpleegd op 18 mei 2021, van https://en.wikipedia.org/wiki/Progressive_enhancement#:%7E:text=Progressive%20enhancement%20is%20a%20strategy,Internet%20connection%20of%20the%20user.
- Progressive Enhancement: What It Is, And How To Use It? (2009, 22 april). Smashing Magazine. Geraadpleegd op 18 mei 2021, van https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/
