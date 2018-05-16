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
Code link https://repl.it/@nidzuled/Linked-Lists
## What is a Linked List?

List of elements called nodes that are connected together or linked together in single file line.
There are two types:
1. Singly linked lists - each node has reference to the node after it or next node.
`(node) -> (node) -> (node) -> (node)`
2. Doubly linked lists - has reference to the node after and before it, or next and previous nodes.
`(node) <-> (node) <-> (node) <-> (node)`

The linked list as whole only needs to know about two node `head node` and `tail node`

Example Node JS Object with 3 properties {value: 7, next: nextNode, prev: prevNode}

## Linked List and Node Constructor Functions

    function LinkedList(){
      this.head = null;
      this.tail = null;
    }
Linked List only has to know about head and tail.

    function Node(value, next, prev){
      this.value = value;
      this.next = next;
      this.prev = prev;
    }
3 properties for Node to function.

    var node1 = new Node(100, 'node2', null);
    console.log(node1);

## Add To Head

    LinkedList.prototype.addToHead = function(value){
      var newNode = new Node(value, this.head, null);
      if (this.head) this.head.prev = newNode;
      else this.tail = newNode;
      this.head = newNode;
    };
If Linked List is empty point head and tail to the new Node. If isnt empty set old Node as next property. And prev will always be `null` because we are adding first element in Linked List.

## Using Add To Head
    var ll = new LinkedList();

    ll.addToHead(100);
    ll.addToHead(200);
    ll.addToHead(300);

    console.log(ll);

## Add To Tail

    LinkedList.prototype.addToTail = function(value){
      var newNode = new Node(value, null, this.tail);
      if(this.tail) this.tail.next = newNode;
      else this.head = newNode;
      this.tail = newNode;
    };
Oposite of `addToHead()` method.

## Testing Add To Tail and Add To Head

    var myLL = new LinkedList();

    myLL.addToTail(10);
    myLL.addToTail(20);
    myLL.addToTail(30);
    myLL.addToHead(100);
    console.log(myLL.tail.prev.prev.prev);

## Remove Head

    LinkedList.prototype.removeHead = function(){
      if(!this.head) return null;
      var val = this.head.value;
      this.head = this.head.next;
      if(this.head) this.head.prev = null;
      else this.tail = null;
  
      return val;
    };

    var myLL = new LinkedList();

    myLL.addToHead(1000);
    myLL.addToHead(2000);
    myLL.addToTail(3000);

    console.log(myLL);

    console.log(myLL.removeHead());

## Remove Tail

    LinkedList.prototype.removeTail = function(){
      if(!this.tail) return null;
      var val = this.tail.value;
      this.tail = this.tail.prev;
      if(this.tail) this.tail.next = null;
      else this.head = null;
  
      return val;
    };
    var myLL = new LinkedList();

    myLL.addToHead('one');
    myLL.addToHead('two');
    myLL.addToHead('three');

    console.log(myLL.removeTail());

## Node Search

    LinkedList.prototype.search = function(searchValue){
      var currentNode = this.head;
      while(currentNode){
         if(currentNode.value == searchValue) return currentNode;
         currentNode = currentNode.next;
      }
      return null;
    };
    var myLL = new LinkedList();

    myLL.addToHead('one');
    myLL.addToHead('two');
    myLL.addToHead('three');
    myLL.addToTail('four');
    console.log(myLL.search('one'));

## Index Of

    LinkedList.prototype.indexOf = function(value){
        var index = 0;
        var indexArr = [];
        var currentNode = this.head;
        while(currentNode){
          if(currentNode.value == value) indexArr.push(index);
          currentNode = currentNode.next;
          index++;
       }
       return indexArr;
    };

## Big O Notation and Calculating the Runtime of a Function

Is used to classify how scalable algorithm or function is, and allow us to estimate worst-case runtime.
What this means is Big O inform us of how the much slower algorithm will run if its input size grows.

### Examples:

#### Constant Runtime or in Big O "0 (1)"

     function log(array){
       console.log(array[0]);
       console.log(array[1]);
     }

     log([1,2,3,4]);
     log([1,2,3,4,6,7,8,9,10]);

#### Linear runtime or in Big O "0 (n)"

    function logAll(array){
      for(var i = 0; i < array.length; i++){
        console.log(array[i]);
      }
    }
    logAll([1,2,3,4]);
    logAll([1,2,3,4,6,7,8,9,10]);
    logAll([1,2,3,4]);
    logAll([1,2,3,4,6,7,8,9,10]);

#### Exponential runtime or in Big O "0 (n^2)"

    function addAndLog(array){
      for(var i = 0; i < array.length; i++){
        for(var j = 0; j < array.length; j++){
          console.log(array[i] + array[j]);
        }
      }
    }
    addAndLog(['A', 'B', 'C']); // 9 pairs logged out
    addAndLog(['A', 'B', 'C', 'D']); // 16 pairs logged out
    addAndLog(['A', 'B', 'C', 'D', 'E']); // 25 pairs logged out

#### Logarithmic runtime or in Big O "0 (log n)"

    function binarySearch(array, key){
      var low = 0;
      var high = array.length - 1;
      var mid;
      var element;
  
      while(low <= high){
        mid = Math.floor((low + high) / 2, 10);
        element = array[mid];
    
        if(element < key) low = mid + 1;
        else if (element > key) high = mid - 1;
        else return mid;
     }
     return -1;
    }

## Linked List Wrap-Up

Linked List have Constant time or O(1) for:
-Adding/removing head
-Adding/removing tail

Searching through Linked List could be done with Liner time complexity O(n).

### Memory Management Benefits:
** Data doesn't have to be stored together

# Binary Search Trees

## What is a Binary Search Tree?

Binary Search Tree is a collection of nodes that are all connected together in a certain way.
it has to have parent and child(s).

## Recursion

    // Factorial (!)
    // 4! = 4 * 3 *2 * 1 = 24
    // 3! = 3 * 2 * 1 = 6

    function factorial(num){
  
      if(num === 1){
        return num;
      }else{
        return num * factorial(num - 1);
      }
  
    }

## Insert Method

    function BST(value){
      this.value = value;
      this.left = null;
      this.right = null;

    }

    BST.prototype.insert = function(value){
      if(value <= this.value){
    
        if(!this.left) this.left = new BST(value);
        else this.left.insert(value);
    
      }else if(value > this.value){
        if(!this.right) this.right = new BST(value);
        else this.right.insert(value);
      }
    };

var bst = new BST(50);

## Contains Method

BST.prototype.contains = function(value){
    if(value === this.value) return true;
    else if (value < this.value){
       if(!this.left) return false;
       else return this.left.contains(value)
    }else if(value > this.value){
       if(!this.right) return false;
       else return this.right.contains(value)
   }
};
## Testing contains
var bst = new BST(50);
bst.insert(30);
bst.insert(70);
bst.insert(100);
bst.insert(60);
bst.insert(59);
bst.insert(20);
bst.insert(45);
bst.insert(35);
bst.insert(85);
bst.insert(105);
bst.insert(10);

console.log(bst.contains(50));