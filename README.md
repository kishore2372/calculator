# Ex.No:06 JavaScript Calculator

## Date: 24.11.2026

## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
  <title>Simple Calculator</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #dfe6e9;
      text-align: center;
    }

    .calculator {
      width: 260px;
      margin: 60px auto;
      padding: 15px;
      background-color: #2d3436;
      border-radius: 10px;
    }

    #display {
      width: 100%;
      height: 50px;
      font-size: 24px;
      text-align: right;
      margin-bottom: 10px;
      padding: 5px;
      box-sizing: border-box;
    }

    button {
      width: 55px;
      height: 55px;
      margin: 3px;
      font-size: 20px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }

    button:hover {
      background-color: #b2bec3;
    }

    .operator {
      background-color: #fdcb6e;
    }

    .equal {
      background-color: #00b894;
      color: white;
    }

    .clear {
      background-color: #d63031;
      color: white;
    }
  </style>
</head>
<body>

  <h2>Simple Calculator</h2>

  <div class="calculator">
    <input type="text" id="display" value="0" readonly>

    <div>
      <button class="clear" onclick="clearAll()">C</button>
      <button onclick="backspace()">DEL</button>
      <button class="operator" onclick="setOperator('%')">%</button>
      <button class="operator" onclick="setOperator('/')">/</button>
    </div>
    <div>
      <button onclick="addNumber('7')">7</button>
      <button onclick="addNumber('8')">8</button>
      <button onclick="addNumber('9')">9</button>
      <button class="operator" onclick="setOperator('*')">*</button>
    </div>
    <div>
      <button onclick="addNumber('4')">4</button>
      <button onclick="addNumber('5')">5</button>
      <button onclick="addNumber('6')">6</button>
      <button class="operator" onclick="setOperator('-')">-</button>
    </div>
    <div>
      <button onclick="addNumber('1')">1</button>
      <button onclick="addNumber('2')">2</button>
      <button onclick="addNumber('3')">3</button>
      <button class="operator" onclick="setOperator('+')">+</button>
    </div>
    <div>
      <button onclick="addNumber('0')">0</button>
      <button onclick="addNumber('.')">.</button>
      <button class="equal" onclick="calculate()" style="width:118px;">=</button>
    </div>
  </div>

  <script>
    var display = document.getElementById("display");

    var firstNumber = "";    // first number typed
    var operator = "";       // + - * / %
    var secondNumber = "";   // second number typed

    // show numbers on the screen
    function updateDisplay() {
      if (secondNumber !== "") {
        display.value = secondNumber;
      } else if (firstNumber !== "") {
        display.value = firstNumber;
      } else {
        display.value = "0";
      }
    }

    // when a number button is clicked
    function addNumber(num) {
      // choose which number we are typing
      if (operator === "") {
        if (num === "." && firstNumber.includes(".")) return;
        firstNumber = firstNumber + num;
      } else {
        if (num === "." && secondNumber.includes(".")) return;
        secondNumber = secondNumber + num;
      }
      updateDisplay();
    }

    // when + - * / % is clicked
    function setOperator(op) {
      if (firstNumber === "") return;

      // if we already have two numbers, calculate first
      if (secondNumber !== "") {
        calculate();
      }
      operator = op;
    }

    // when = is clicked
    function calculate() {
      if (firstNumber === "" || operator === "" || secondNumber === "") return;

      var a = parseFloat(firstNumber);
      var b = parseFloat(secondNumber);
      var result = 0;

      if (operator === "+") {
        result = a + b;
      } else if (operator === "-") {
        result = a - b;
      } else if (operator === "*") {
        result = a * b;
      } else if (operator === "/") {
        if (b === 0) {
          display.value = "Cannot divide by 0";
          clearAll(false);
          return;
        }
        result = a / b;
      } else if (operator === "%") {
        result = a % b;
      }

      // fix long decimals like 0.30000000004
      result = parseFloat(result.toFixed(10));

      firstNumber = result.toString();
      secondNumber = "";
      operator = "";
      display.value = firstNumber;
    }

    // C button
    function clearAll(resetScreen) {
      firstNumber = "";
      operator = "";
      secondNumber = "";
      if (resetScreen !== false) {
        display.value = "0";
      }
    }

    // DEL button
    function backspace() {
      if (secondNumber !== "") {
        secondNumber = secondNumber.slice(0, -1);
      } else if (operator !== "") {
        operator = "";
      } else {
        firstNumber = firstNumber.slice(0, -1);
      }
      updateDisplay();
    }
  </script>

</body>
</html>
```


## OUTPUT

![alt text](<Screenshot 2026-12-12 100929.png>)


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.


