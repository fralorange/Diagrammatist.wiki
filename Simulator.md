## Simulator 

## 1. Process
**Description**: The process element allows you to enter any Lua code and execute it in the context of the simulator.

**Programming**: To add Lua code, simply type it into the process block, e.g.:

```lua
a = 10
```
This code will be executed when the simulator starts.

## 2. I/O element
**Description**: The I/O element is used to receive data from the user or to output information to the screen. It works with Lua's print() and read() methods.

**Programming**:

- To output information, use the print("message") method, which is similar to the standard Lua function.
- To input data, use the read() method with parameters - for example, "a", "b", and so on, which will be named variables.
```lua
print("Enter a value for variable a:")
a = read("a")
print("You have entered: ", a)
```

## 3. Condition element
**Description**: This element performs a condition check, returning a boolean value via return. It is used to create logical conditions in the simulator.

**Programming**: In the condition block, you need to write a Lua expression that returns true or false. For example:

```lua
return a > b
```
This code will return true if the value of variable a is greater than the value of variable b.

## 4. Connector element
**Description**: The connector element is used to link simulator blocks. It connects two elements using container text and labels.

**Programming**: Connectors must have the same labels to work properly in the simulator. For example, if two blocks are labeled #B, they will be connected.

## 5. Preparation Block
**Description**: This element is used to create loops with a parameter using the loop() method from Lua code. It can be used to set the iterator variable, start and end values, and step.

**Programming**: To create a loop, you need to call loop() with four parameters:

1. The name of the variable.
2. The initial value.
3. End value.
4. Step (optional).

Example code in Lua:

```lua
loop("i", 1, 10, 2)
```
This loop will increment the variable i from 1 to 10 in increments of 2.

## 6. Predefined process block
**Description**: This element allows a predefined process to be added to the simulator. It can be represented as a .lua file with a Lua function or as a .dgmf file with the simulation to be used as a function.

**Programming**:

- To use a .lua file containing a function, simply import the file into the simulator code.
- To add a .dgmf file, create a "start" block with the function signature, e.g.:

```lua
insertSort(arr)
```
If the function is to return a value, an I/O element with return <return value> must be added before the "end" block to return the result from the function.