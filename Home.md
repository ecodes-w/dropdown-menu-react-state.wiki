Welcome to the dropdown-menu-react-state wiki!

This app renders a dropdown menu. The user can select an item from the menu and that name will be displayed on the screen. 

The app is formed of three components: the Parent, Child and Sibling component. 

The Parent component is an stateful component and the other two are stateless components

The Child component updates the state of Parent, and the state is displayed in the Sibling Component. 



https://user-images.githubusercontent.com/121530929/209869408-74e37af5-ac1d-4d74-91ea-43813c3c8591.mp4

![siblingComponet_](https://user-images.githubusercontent.com/121530929/209869536-9544cde1-5515-47f2-9074-4d8650ea8f20.png)


In this project I learned how **stateless components inherit from stateful components**. 

Here is a review of the code:

* A stateful component class defines a function that calls this.setState. (Parent.js, lines 15-19)

* The stateful component passes that function down to a stateless component. (Parent.js, line 24)

* That stateless component class defines a function that calls the passed-down function, and that can take an event object as an argument. (Child.js, lines 10-13)

* The stateless component class uses this new function as an event handler. (Child.js, line 20)

* When an event is detected, the parent’s state updates. (A user selects a new dropdown menu item)

* The stateful component class passes down its state, distinct from the ability to change its state, to a different stateless component. (Parent.js, line 25)

* That stateless component class receives the state and displays it. (Sibling.js, lines 5-10)

* An instance of the stateful component class is rendered. One stateless child component displays the state, and a different stateless child component displays a way to change the state. (Parent.js, lines 23-26)

* This pattern occurs in React all the time! The more that you see it, the more that its elegance will become clear.

* Being introduced to this pattern is your first step towards understanding how React apps fit together! You’ll get more practice using it throughout this course, as well as in the course after this one.

