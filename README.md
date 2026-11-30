# **Huffman Coding**

## **Aim**

To implement Huffman coding to compress the data using Python.

---

## **Software Required**

1. Anaconda - Python 3.7

---

# **Algorithm**

### **Step 1:**

Get the input string.

### **Step 2:**

Create tree nodes.

### **Step 3:**

Calculate the frequency of occurrence of each character in the input string.

### **Step 4:**

Build the Huffman tree by combining nodes with the lowest frequencies.

### **Step 5:**

Generate Huffman codes for each character.

### **Step 6:**

Print the characters and their corresponding Huffman codes.

---

# **Program**

## **Huffman Coding Implementation Using Python**

```python
# Experiment - Huffman Coding

# Step 1: Get the input string
input_string = "AJINAJOSHPIN"

# Step 2: Calculate frequency of each character
frequency = {}

for char in input_string:
    if char in frequency:
        frequency[char] += 1
    else:
        frequency[char] = 1


# Step 3: Create tree nodes
nodes = [[char, freq] for char, freq in frequency.items()]


# Step 4: Build Huffman Tree
while len(nodes) > 1:

    # Sort nodes based on frequency
    nodes = sorted(nodes, key=lambda x: x[1])

    # Pick two nodes with lowest frequency
    left = nodes.pop(0)
    right = nodes.pop(0)

    # Create new node with combined frequency
    new_node = [[left, right], left[1] + right[1]]

    nodes.append(new_node)


# Final Huffman Tree
huffman_tree = nodes[0]


# Step 5: Generate Huffman Codes
huffman_codes = {}


def generate_codes(tree, code=""):

    # Leaf node
    if isinstance(tree[0], str):
        huffman_codes[tree[0]] = code

    # Internal node
    else:
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")


generate_codes(huffman_tree)


# Step 6: Print characters and Huffman codes

print("Character | Huffman Code")
print("-------------------------")

for char, code in huffman_codes.items():
    print(f"    {char}    |    {code}")
```

---

# **Output**

## **Print the Characters and their Huffman Codes**

<img width="1280" height="139" alt="444962769-222ee57c-d15c-496d-88a6-119036340040" src="https://github.com/user-attachments/assets/ecae7247-2637-4bb4-a1cc-dc2c27512d7e" />

<img width="1280" height="171" alt="444962785-3d77b427-ebce-4b39-8b8a-e595452ae553" src="https://github.com/user-attachments/assets/b57e585a-0ca8-478c-bec5-f51519bc1183" />

---

# **Result**

Thus, the **Huffman Coding algorithm** was successfully implemented to compress the data using Python programming.
