# Ex.06-BMI-calculator-using-React

# Date: 06/12/2026
# RegNo.:212224230008
# AIM
To create a BMI calculator using React Router

# ALGORITHM
# STEP 1 State Initialization
Manage the current page (Home or Calculator) using React Router.

# STEP 2 User Input
Accept weight and height inputs from the user.

# STEP 3 BMI Calculation
Calculate the BMI based on user input.

# STEP 4 Categorization
Classify the BMI result into categories (Underweight, Normal weight, Overweight, Obesity).

# STEP 5 Navigation
Navigate between pages using React Router.

# PROGRAM
App.jsx
```
import { useState } from "react";
import "./App.css";

function App() {
  const [weight, setWeight] = useState("");
  const [height, setHeight] = useState("");
  const [bmi, setBmi] = useState("");

  function calculate() {
    if (weight > 0 && height > 0) {
      let result = weight / ((height / 100) ** 2);
      setBmi(result.toFixed(2));
    } else {
      alert("Enter valid weight and height");
    }
  }

  return (
    <div className="calculator">
      <h1>BMI Calculator</h1>

      <input type="number" placeholder="Weight (kg)"
        onChange={e => setWeight(e.target.value)} />

      <input type="number" placeholder="Height (cm)"
        onChange={e => setHeight(e.target.value)} />

      <button onClick={calculate}>Calculate BMI</button>

      <h2>BMI: {bmi}</h2>
    </div>
  );
}

export default App;
```

App.css
```
body {
    background: lightblue;
    font-family: Arial;
    text-align: center;
    color: black;
}

.calculator {
    background: white;
    width: 300px;
    margin: 50px auto;
    padding: 25px;
    border-radius: 10px;
}

h1 {
    color: black;
    font-size: 30px;
    line-height: 1.3;
}

input {
    width: 80%;
    padding: 10px;
    margin: 10px;
}

button {
    background: black;
    color: white;
    padding: 12px;
    border: none;
    cursor: pointer;
}
h2 {
    color: black;
}

```

# Output :

<img width="1535" height="910" alt="image" src="https://github.com/user-attachments/assets/934a8e91-c391-4413-bb1e-b600f0ada4be" />

<img width="1534" height="906" alt="image" src="https://github.com/user-attachments/assets/bf0715c3-38c1-4f19-94b3-0f558034e5df" />

# Result :
The program for creating BMI Calculator using React Router is executed successfully.
