# Binary Search Trees
[https://repl.it/@nidzuled/Binary-Search-Trees](https://repl.it/@nidzuled/Binary-Search-Trees)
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

## Testing Depth First Traversal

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

    bst.depthFirstTraversal(log);
    
    function log(value){
       console.log(value);
    }

## Refactoring Depth First Traversal Method

    BST.prototype.depthFirstTraversal = function(iteratorFunc, order){
        if(this.left) this.left.depthFirstTraversal(iteratorFunc, order)
        if(order === 'in-order') iteratorFunc(this.value)
        if(this.right) this.right.depthFirstTraversal(iteratorFunc, order)
    };

## Testing Depth First Traversal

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

    bst.depthFirstTraversal(log, 'in-order');
    
    function log(value){
       console.log(value);
    }

## Depth First Traversal - Pre-Order

    BST.prototype.depthFirstTraversal = function(iteratorFunc, order){
        if(order === 'pre-order') iteratorFunc(this.value)
        if(this.left) this.left.depthFirstTraversal(iteratorFunc, order)
        if(order === 'in-order') iteratorFunc(this.value)
        if(this.right) this.right.depthFirstTraversal(iteratorFunc, order)
    };

## Testing Depth First Traversal - Pre-Order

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

    bst.depthFirstTraversal(log, 'pre-order');
    
    function log(value){
       console.log(value);
    }

## Depth First Traversal - Post-Order

    BST.prototype.depthFirstTraversal = function(iteratorFunc, order){
        if(order === 'pre-order') iteratorFunc(this.value)
        if(this.left) this.left.depthFirstTraversal(iteratorFunc, order)
        if(order === 'in-order') iteratorFunc(this.value)
        if(this.right) this.right.depthFirstTraversal(iteratorFunc, order)
        if(order === 'post-order') iteratorFunc(this.value)
    };

## Testing Depth First Traversal - Pre-Order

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

    bst.depthFirstTraversal(log, 'post-order');
    
    function log(value){
       console.log(value);
    }

## Breadth First Traversal

    BST.prototype.breadthFirstTraversal = function(iteratorFunc){
        var queue = [this];
        while(queue.length){
            var treeNode = queue.shift();
            iteratorFunc(treeNode);
            if (treeNode.left) queue.push(treeNode.left)
            if (treeNode.right) queue.push(treeNode.right)
        }
    };

## Testing Depth First Traversal - Pre-Order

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

    bst.breadthFirstTraversal(log);
    
    function log(node){
       console.log(node.value);
    }