# Ex06 BMI Calculator
## Date: 10.12.2026

## AIM
To create a BMI calculator using React Router 

## ALGORITHM
### STEP 1 State Initialization
Manage the current page (Home or Calculator) using React Router.

### STEP 2 User Input
Accept weight and height inputs from the user.

### STEP 3 BMI Calculation
Calculate the BMI based on user input.

### STEP 4 Categorization
Classify the BMI result into categories (Underweight, Normal weight, Overweight, Obesity).

### STEP 5 Navigation
Navigate between pages using React Router.

## PROGRAM
### App.jsx
```jsx

import React from "react";
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Home from "./Home";
import BMICalculator from "./BMICalculator";
import "./App.css";

function App() {
    return (
        <BrowserRouter>
            <Routes>
                <Route path="/" element={<Home />} />
                <Route path="/calculator" element={<BMICalculator />} />
            </Routes>
        </BrowserRouter>
    );
}

export default App;

```
### main.jsx
```jsx

import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";
import "./index.css";

ReactDOM.createRoot(document.getElementById("root")).render(
    <React.StrictMode>
        <App />
    </React.StrictMode>
);

```
### Home.jsx
```jsx

import React from "react";
import { useNavigate } from "react-router-dom";

function Home() {
    const navigate = useNavigate();

    return (
        <div className="home-page">
            <div className="home-card">
                <div className="home-icon">⚖️</div>

                <h1>BMI Calculator</h1>

                <p>
                    Check your Body Mass Index and understand
                    your weight category with a simple calculation.
                </p>

                <button onClick={() => navigate("/calculator")}>
                    Get Started →
                </button>
            </div>
        </div>
    );
}

export default Home;

```

### BMICalculator.jsx
```jsx

import React, { useState } from "react";
import { useNavigate } from "react-router-dom";

function BMICalculator() {
    const [weight, setWeight] = useState("");
    const [height, setHeight] = useState("");
    const [bmi, setBmi] = useState(null);
    const [category, setCategory] = useState("");
    const navigate = useNavigate();

    const calculateBMI = () => {
        const w = Number(weight);
        const h = Number(height);

        if (!weight || !height || w <= 0 || h <= 0) {
            alert("Please enter valid weight and height!");
            return;
        }

        const heightInMeters = h / 100;
        const result = w / (heightInMeters * heightInMeters);

        setBmi(result.toFixed(2));

        if (result < 18.5) {
            setCategory("Underweight");
        } else if (result < 25) {
            setCategory("Normal Weight");
        } else if (result < 30) {
            setCategory("Overweight");
        } else {
            setCategory("Obesity");
        }
    };

    const clearFields = () => {
        setWeight("");
        setHeight("");
        setBmi(null);
        setCategory("");
    };

    return (
        <div className="calculator-page">
            <div className="bmi-card">

                <h1>BMI Calculator</h1>
                <p className="description">
                    Enter your details to calculate your BMI.
                </p>

                <label>Weight (kg)</label>
                <input
                    type="number"
                    placeholder="Enter your weight"
                    value={weight}
                    onChange={(e) => setWeight(e.target.value)}
                />

                <label>Height (cm)</label>
                <input
                    type="number"
                    placeholder="Enter your height"
                    value={height}
                    onChange={(e) => setHeight(e.target.value)}
                />

                <button className="calculate-btn" onClick={calculateBMI}>
                    Calculate BMI
                </button>

                <button className="clear-btn" onClick={clearFields}>
                    Clear
                </button>

                {bmi !== null && (
                    <div className="result">
                        <h2>Your BMI: {bmi}</h2>
                        <p>Category: <strong>{category}</strong></p>
                    </div>
                )}

                <button
                    className="back-btn"
                    onClick={() => navigate("/")}
                >
                    ← Back to Home
                </button>

            </div>
        </div>
    );
}

export default BMICalculator;

```

### style.css
```css

.home-page,
.calculator-page {
    min-height: 100vh;
    width: 100%;
    background: linear-gradient(135deg, #fff4e9, #fce1cc, #fff0df);
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
    font-family: Arial, sans-serif;
    color: #604333;
}

/* Main Cards */
.home-card,
.bmi-card {
    width: 400px;
    max-width: 100%;
    padding: 35px;
    background: #fffaf5;
    border: 1px solid #f3c9aa;
    border-radius: 22px;
    text-align: center;
    box-shadow: 0 15px 40px rgba(153, 94, 53, 0.12);
}

/* Home Page */
.home-icon {
    font-size: 55px;
    margin-bottom: 15px;
}

.home-card h1,
.bmi-card h1 {
    color: #c8794b;
    margin-bottom: 15px;
}

.home-card p,
.description {
    color: #99745e;
    line-height: 1.6;
    margin-bottom: 25px;
}

/* Calculator Form */
.bmi-card {
    text-align: left;
}

.bmi-card h1,
.bmi-card .description {
    text-align: center;
}

.bmi-card label {
    display: block;
    color: #80563e;
    margin: 15px 0 8px;
    font-weight: bold;
}

.bmi-card input {
    width: 100%;
    padding: 13px;
    border: 1px solid #edc4a5;
    border-radius: 10px;
    background: #fff3e9;
    color: #604333;
    font-size: 15px;
    outline: none;
}

.bmi-card input::placeholder {
    color: #bd9b83;
}

.bmi-card input:focus {
    border-color: #e9a477;
    box-shadow: 0 0 0 3px rgba(233, 164, 119, 0.15);
}

/* Buttons */
button {
    width: 100%;
    padding: 13px;
    border: none;
    border-radius: 10px;
    font-size: 15px;
    font-weight: bold;
    cursor: pointer;
    margin-top: 15px;
    transition: 0.3s;
}

.home-card button,
.calculate-btn {
    background: #e9a477;
    color: #fffaf5;
}

.clear-btn {
    background: #f5dfcf;
    color: #986344;
}

.back-btn {
    background: transparent;
    border: 1px solid #e9a477;
    color: #bd7950;
}

button:hover {
    filter: brightness(1.05);
    transform: translateY(-2px);
}

/* BMI Result */
.result {
    background: #fff0e3;
    border: 1px solid #edc09e;
    border-radius: 12px;
    padding: 18px;
    margin-top: 20px;
    text-align: center;
}

.result h2 {
    color: #c8794b;
    margin-bottom: 10px;
}

.result p {
    color: #80563e;
}

/* Responsive Design */
@media (max-width: 480px) {
    .home-card,
    .bmi-card {
        padding: 25px;
    }

    .home-card h1,
    .bmi-card h1 {
        font-size: 25px;
    }
}


```
## OUTPUT

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/8be5e4db-101f-48d3-93d3-929c757cf566" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/27dea71b-a13c-4a03-9a86-31e2754f85c4" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/aebd4ddd-db8a-4733-a131-b79eeeb62b74" />


## RESULT
The program for creating BMI Calculator using React Router is executed successfully.
