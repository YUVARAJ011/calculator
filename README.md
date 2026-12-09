# Ex.No:06 JavaScript Calculator
## Date:09-12-2026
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

          <html>
          <head>
              <title>Calculator</title>
              <style>
                  .calc { width: 200px; margin: 50px auto; text-align: center; }
                  input { width: 180px; height: 30px; margin-bottom: 10px; text-align: right; }
                  button { width: 42px; height: 42px; margin: 2px; }
              </style>
          </head>
          <body>
              <div class="calc">
                  <input type="text" id="display" readonly><br>
                  <button onclick="add('7')">7</button>
                  <button onclick="add('8')">8</button>
                  <button onclick="add('9')">9</button>
                  <button onclick="add('/')">/</button><br>
                  <button onclick="add('4')">4</button>
                  <button onclick="add('5')">5</button>
                  <button onclick="add('6')">6</button>
                  <button onclick="add('*')">*</button><br>
                  <button onclick="add('1')">1</button>
                  <button onclick="add('2')">2</button>
                  <button onclick="add('3')">3</button>
                  <button onclick="add('-')">-</button><br>
                  <button onclick="add('0')">0</button>
                  <button onclick="clr()">C</button>
                  <button onclick="calc()">=</button>
                  <button onclick="add('+')">+</button>
              </div>
          
              <script>
                  let d = document.getElementById('display');
                  function add(v) { d.value += v; }
                  function clr() { d.value = ''; }
                  function calc() { d.value = eval(d.value); }
              </script>
          </body>
          </html>



## OUTPUT
<img width="1912" height="967" alt="Screenshot 2026-12-09 123700" src="https://github.com/user-attachments/assets/f8713d5e-c88f-4331-a1b8-60e327102c66" />


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.


