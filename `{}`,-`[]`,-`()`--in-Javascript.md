# Javascript 中 `{}`, `[]`, `()` 的常见语法：

## **1. `{}` (Curly Braces/花括号)**

*   **Object Literal:** Defines an object, a collection of key-value pairs.  定义对象，键值对的集合。
    ```javascript
    const myObject = { name: "Alice", age: 30 };
    ```
*   **Block Statement:**  Groups zero or more statements.  组合零或多个语句。
    ```javascript
    if (true) { console.log("This is a block."); }
    ```
*   **Destructuring Assignment:**  Extracts values from objects (or arrays).  从对象（或数组）中提取值。
    ```javascript
    const { name, age } = myObject;
    ```
*   **Function Body:**  Encloses the code to be executed when a function is called.  包裹函数调用时要执行的代码。
    ```javascript
    function greet() { console.log("Hello!"); }
    ```
*   **Import/Export Statements:**  Specifies named imports or exports.  指定命名导入或导出。
    ```javascript
    import { myFunction, myVariable } from './module.js';
    export { myFunction, myVariable };
    ```

## **2. `[]` (Square Brackets/方括号)**

*   **Array Literal:** Defines an array, an ordered list of values.  定义数组，一个有序的值列表。
    ```javascript
    const myArray = [1, 2, 3, "hello"];
    ```
*   **Array/Object Access:**  Accesses an element in an array by index or a property in an object by key.  通过索引访问数组中的元素，或通过键访问对象中的属性。
    ```javascript
    console.log(myArray[0]);
    ```
*   **Computed Property Names:**  Allows using a variable or expression as a property name in an object literal.  允许在对象字面量中使用变量或表达式作为属性名。
    ```javascript
    const keyName = "dynamicKey";
    const myObject = { [keyName]: "someValue" };
    ```
*   **Destructuring Assignment (Arrays):** Extracts values from arrays.  从数组中提取值。
    ```javascript
    const [first, second] = myArray;
    ```

## **3. `()` (Parentheses/圆括号)**

*   **Function Call:** Invokes a function, including constructor calls with `new` and type conversion functions. 调用函数，包括使用 `new` 的构造函数调用和类型转换函数。
    ```javascript
    greet(); // Regular function call
    const myDate = new Date(); // Constructor function call
    const num = Number("42"); // Type conversion function call
    ```
*   **Function Definition:**  Encloses the parameters of a function.  包裹函数的参数。
    ```javascript
    function add(a, b) { return a + b; }
    ```
*   **Grouping Expressions:**  Controls the order of operations.  控制运算顺序。
    ```javascript
    const result = (2 + 3) * 4;
    ```
*   **Conditional Statements:**  Encloses the condition in `if`, `else if`, `while`, and `for` statements. 包裹条件语句的条件。
    ```javascript
    if (x > 0) { console.log("Positive"); }
    ```
*   **Immediately Invoked Function Expression (IIFE):**  Defines and executes a function immediately.  定义并立即执行的函数表达式。
    ```javascript
    (function() { console.log("IIFE executed!"); })();
    ```
*   **Arrow Function Syntax:** Shorthand syntax for defining functions, especially for parameters. 定义函数的简写语法，特别是参数部分。
    ```javascript
    const square = (x) => x * x; // 参数使用圆括号 (可选，但建议为了清晰)
    const square = x => x * x;   // 只有一个参数时，圆括号可以省略
    ```