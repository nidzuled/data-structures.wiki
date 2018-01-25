# Introduction to Data Structures and Important Concepts
## Constructor Functions and the this Keyword

    function User(firstName, lastName, age, gender){
      this.firstName = firstName;
      this.lastName = lastName;
      this.age = age;
      this.gender = gender;
    }

`this` - refers to object that is been created by constructor function.

    var user1 = new User('Nik', 'Dimic', 27, 'male')
    user1;
    var user200 = new User('Milena', 'Nikolic', 25, 'female')

## The Prototype Object

`User.prototype.emailDomain = '@gmail.com'`

`user1` - we can find it in dunder proto (`__proto__`)

`__proto__` is the actual object that is used in the lookup chain to resolve methods, etc.
 
`prototype` is the object that is used to build `__proto__` when you create an object with `new`:

### Adding method in prototype 

    User.prototype.getEmailAddress = function(){

      return this.firstName + this.lastName + this.emailDomain;
    }
# Linked Lists

## What is a Linked List?

List of elements called nodes that are connected together or linked together in single file line.
There are two types:
1. Singly linked lists - each node has reference to the node after it or next node.
`(node) -> (node) -> (node) -> (node)`
2. Doubly linked lists - has reference to the node after and before it, or next and previous nodes.
`(node) <-> (node) <-> (node) <-> (node)`

The linked list as whole only needs to know about two node `head node` and `tail node`

Example Node JS Object with 3 properties {value: 7, next: nextNode, prev: prevNode}