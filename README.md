Binary Tree Creation in C (Basic Example)

This project demonstrates how to create a Binary Tree in C using dynamic memory allocation.

The program manually creates a simple binary tree and prints the Inorder Traversal result.

🧾 Program Description

The program:

Defines a Node structure with:

data

left pointer

right pointer

Uses dynamic memory allocation (malloc) to create nodes.

Manually constructs the following binary tree:

        1
       / \
      2   3
     / \
    4   5

Prints the Inorder traversal output.

🧠 Concepts Used

Structures in C

Pointers

Binary Tree Data Structure

Dynamic Memory Allocation (malloc)

Tree Traversal (Inorder Concept)

🌳 Inorder Traversal

Inorder traversal follows the order:

Left → Root → Right

For the above tree, the inorder traversal is:

4 2 5 1 3
📤 Sample Output
Inorder: 4 2 5 1 3
🚀 How to Run
🔹 Compile the Program
gcc main.c -o output
🔹 Run the Program
./output

(For Windows)

output.exe
📂 Project Structure
📁 binary-tree-basic
 ├── main.c
 └── README.md
⚠️ Note

Traversal logic is not implemented using recursion.

The output is printed manually.

Memory is not freed using free().

🔧 Possible Improvements

Implement recursive inorder traversal function.

Add preorder and postorder traversal.

Add dynamic insertion.

Free allocated memory before exit.

Make program menu-driven.

👨‍💻 Author


B.Tech Student

If you want, I can also provide:

⭐ Full traversal implementation (Inorder, Preorder, Postorder)

⭐ Binary Search Tree version

⭐ Menu-driven Tree program

⭐ Short lab submission version
