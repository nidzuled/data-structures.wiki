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

## Depth First Traversal - In-Order

    BST.prototype.depthFirstTraversal = function(iteratorFunc){
        if(this.left) this.left.depthFirstTraversal(iteratorFunc)
        iteratorFunc(this.value)
        if(this.right) this.right.depthFirstTraversal(iteratorFunc)


    };