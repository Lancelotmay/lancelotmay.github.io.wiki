Javascript 中 `{}`, `[]`, `()` 的常见语法：

## 1. `{}` (Curly Braces/花括号)

*   **Object Literal:**  Defines an object, a collection of key-value pairs.  定义对象，键值对的集合。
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

## 2. `[]` (Square Brackets/方括号)

*   **Array Literal:** Defines an array, an ordered list of values.  定义数组，一个有序的值列表。
    ```javascript
    const myArray = [1, 2, 3, "hello"];
    ```
*   **Array/Object Access:**  Accesses an element in an array by index or a property in an object by key.  通过索引访问数组中的元素，或通过键访问对象中的属性。
    ```javascript
    console.log(myArray[0]);  // Accessing array element
    console.log(myObject["name"]); // Accessing object property (alternative to myObject.name)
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
*   **Named imports for reserved words or invalid identifiers**, using string literals within square brackets.命名导入中，处理保留字或非法标识符导出，使用方括号内的字符串字面量。
    ```javascript
    import { ['default'] as myDefault } from './module.js';
    ```
    

## 3. `()` (Parentheses/圆括号)

*   **Function Call:** Invokes a function.  调用函数。
    ```javascript
    greet();
    ```
*   **Function Definition:**  Encloses the parameters of a function.  包裹函数的参数。
    ```javascript
    function add(a, b) { return a + b; }
    ```
*   **Grouping Expressions:**  Controls the order of operations.  控制运算顺序。
    ```javascript
    const result = (2 + 3) * 4;  // Parentheses force addition before multiplication
    ```
*   **Conditional Statements:**  Encloses the condition in `if`, `else if`, `while`, and `for` statements. 包裹 `if`, `else if`, `while`, 和 `for` 语句中的条件。
    ```javascript
    if (x > 0) { console.log("Positive"); }
    ```
*   **Immediately Invoked Function Expression (IIFE):**  Defines and executes a function immediately.  定义并立即执行一个函数。
    ```javascript
    (function() { console.log("IIFE executed!"); })();
    ```
*   **Arrow Function Syntax:**  Shorthand syntax for defining functions (when the body is a single expression, or when no explicit `return` is needed).  定义函数的简写语法 (当函数体是单个表达式，或不需要显式 `return` 时)。
    ```javascript
    const square = (x) => x * x; //或 const square = x => x * x;
    ```
*   **`new` Operator:** Used to create instances of objects defined by constructor functions or classes. 用于创建构造函数或类定义的对象的实例。
    ```javascript
    const myDate = new Date();
    ```
*   **Type Conversion/Casting:** Can be used for some basic type conversions. 可用于一些基本的类型转换.
    ```javascript
    const numString = "42";
    const num = Number(numString);
    ```

