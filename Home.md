To better understand how recursion works in finding sum of leaf nodes and the node itself in a Binary Tree, below tree and return statements can be helpful.
**Tree Structure:**  

                                 10  
                              /      \
         ``                    8         14
                           /   \       /  \
                          5     9     12    15
                        /   \        /  \     \
                       4     6      11  13     16
	//to know what exactly is getting returned at each iteration of recursive function sumLeafNodes, just print the return statement. 
	
    public static int sumLeafNodes(Node root) {
    if (root == null)
    return 0;		
    System.out.println(root.data +" "+ sumLeafNodes(root.left) +" "+ sumLeafNodes(root.right));
    return root.data + sumLeafNodes(root.left) + sumLeafNodes(root.right);		
    }    
    
OUTPUT:



* 4 0 0
* 6 0 0
* 5 4 6
* 4 0 0
* 6 0 0
* 9 0 0
* 8 15 9
* 4 0 0
* 6 0 0
* 5 4 6
* 4 0 0
* 6 0 0
* 9 0 0
* 11 0 0
* 13 0 0
* 12 11 13
* 11 0 0
* 13 0 0
* 16 0 0
* 15 0 16
* 16 0 0
* 14 36 31
* 11 0 0
* 13 0 0
* 12 11 13
* 11 0 0
* 13 0 0
* 16 0 0
* 15 0 16
* 16 0 0
* 10 32 81
* 4 0 0
* 6 0 0
* 5 4 6
* 4 0 0
* 6 0 0
* 9 0 0
* 8 15 9
* 4 0 0
* 6 0 0
* 5 4 6
* 4 0 0
* 6 0 0
* 9 0 0
* 11 0 0
* 13 0 0
* 12 11 13
* 11 0 0
* 13 0 0
* 16 0 0
* 15 0 16
* 16 0 0
* 14 36 31
* 11 0 0
* 13 0 0
* 12 11 13
* 11 0 0
* 13 0 0
* 16 0 0
* 15 0 16
* 16 0 0
* 123
