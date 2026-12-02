<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BMI and Health Calculator</title>
    <style>
        /* General layout and background setup */
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f7f6; /* Soft light gray background */
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center; /* Centers components horizontally */
        }
        
        /* Styled box container for inputs and tables */
        .container {
            background-color: #ffffff; /* White background for the card element */
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1); /* Subtle shadow effect */
            max-width: 450px;
            width: 100%;
            margin-bottom: 20px;
        }
        
        h2 {
            text-align: center;
            color: #333;
        }
        
        /* Spacing for form rows */
        .input-group {
            margin-bottom: 15px;
        }
        
        /* Input labels configuration */
        .input-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
            color: #555;
        }
        
        /* Text inputs and dropdown selection styling */
        .input-group input, .input-group select {
            width: 100%;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 4px;
            box-sizing: border-box; /* Prevents padding from breaking layout width */
        }
        
        /* Primary blue calculate button */
        button {
            width: 100%;
            padding: 12px;
            background-color: #007bff;
            color: white;
            border: none;
            border-radius: 4px;
            font-size: 16px;
            cursor: pointer;
            font-weight: bold;
        }
        
        /* Hover effect to give interactive feedback */
        button:hover {
            background-color: #0056b3;
        }
        
        /* Invisible by default, pops up to display the calculated result */
        .result-box {
            margin-top: 20px;
            padding: 15px;
            border-radius: 4px;
            text-align: center;
            font-size: 18px;
            font-weight: bold;
            display: none; /* Controlled by JavaScript */
        }
        
        /* Classification table layout */
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
            background-color: white;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
            border-radius: 4px;
            overflow: hidden;
        }
        
        th, td {
            padding: 12px;
            text-align: left;
            border-bottom: 1px solid #ddd;
        }
        
        th {
            background-color: #333;
            color: white;
        }
        
        /* Specific health colors requested by user (Soft variations for readability) */
        .underweight {
            background-color: #ffe0b2 !important; /* Pastel Orange background */
            color: #e65100; /* Dark orange text */
        }
        .normal {
            background-color: #c8e6c9 !important; /* Pastel Green background */
            color: #2e7d32; /* Dark green text */
        }
        .overweight, .obese {
            background-color: #ffcdd2 !important; /* Pastel Red background */
            color: #c62828; /* Dark red text */
        }
        
        /* Adds a bold border effect to the user's active status category row */
        .active-row {
            border: 3px solid #333;
            font-weight: bold;
        }
    </style>
</head>
<body>

<!-- Main Form Section -->
<div class="container">
    <h2>BMI & Health Calculator</h2>
    
    <!-- User Input: Weight -->
    <div class="input-group">
        <label for="weight">Weight (kg):</label>
        <input type="number" id="weight" placeholder="e.g., 70" step="0.1" required>
    </div>

    <!-- User Input: Height -->
    <div class="input-group">
        <label for="height">Height (cm):</label>
        <input type="number" id="height" placeholder="e.g., 175" required>
    </div>

    <!-- User Input: Gender Select -->
    <div class="input-group">
        <label for="gender">Gender:</label>
        <select id="gender">
            <option value="male">Male</option>
            <option value="female">Female</option>
        </select>
    </div>

    <!-- User Input: Age -->
    <div class="input-group">
        <label for="age">Age:</label>
        <input type="number" id="age" placeholder="e.g., 25" required>
    </div>

    <!-- Trigger Button for Calculation Script -->
    <button onclick="calculateBMI()">Calculate BMI & Health Status</button>

    <!-- Calculation result container (Hidden by default) -->
    <div id="result" class="result-box"></div>
</div>

<!-- Reference Classification Table Section -->
<div class="container" style="max-width: 600px;">
    <h3>BMI Classification Table</h3>
    <table id="bmiTable">
        <thead>
            <tr>
                <th>BMI Range</th>
                <th>Classification</th>
                <th>Health Color</th>
            </tr>
        </thead>
        <tbody>
            <!-- Row ids are used by JS to highlight matching range -->
            <tr id="row-underweight" class="underweight">
                <td>Below 18.5</td>
                <td>Underweight</td>
                <td>Orange</td>
            </tr>
            <tr id="row-normal" class="normal">
                <td>18.5 – 24.9</td>
                <td>Normal weight</td>
                <td>Green</td>
            </tr>
            <tr id="row-overweight" class="overweight">
                <td>25.0 – 29.9</td>
                <td>Overweight</td>
                <td>Red</td>
            </tr>
            <tr id="row-obese" class="obese">
                <td>30.0 and above</td>
                <td>Obesity</td>
                <td>Red</td>
            </tr>
        </tbody>
    </table>
</div>

<script>
    /**
     * Primary function that parses user input data, processes BMI formulas,
     * updates DOM components, and toggles custom table styling classes.
     */
    function calculateBMI() {
        // Retrieve raw values from DOM input elements
        const weight = parseFloat(document.getElementById('weight').value);
        const heightCm = parseFloat(document.getElementById('height').value);
        const age = parseInt(document.getElementById('age').value);
        const gender = document.getElementById('gender').value;
        const resultDiv = document.getElementById('result');

        // Validation safety block: Stop script if metrics are empty or 0
        if (!weight || !heightCm || !age) {
            alert("Please fill out all fields correctly.");
            return;
        }

        // Standard BMI Logic Formula: weight (kg) / (height (m)^2)
        const heightM = heightCm / 100; // Convert standard centimeters to meters
        const bmi = (weight / (heightM * heightM)).toFixed(1); // Calculate and round to 1 decimal place

        // State trackers initialized for conditional tracking
        let status = "";
        let className = "";
        let rowId = "";

        // Evaluates numerical ranges to assign user status classifications and table IDs
        if (bmi < 18.5) {
            status = "Underweight";
            className = "underweight"; // Class targets Orange styling
            rowId = "row-underweight";
        } else if (bmi >= 18.5 && bmi <= 24.9) {
            status = "Normal weight";
            className = "normal"; // Class targets Green styling
            rowId = "row-normal";
        } else if (bmi >= 25 && bmi <= 29.9) {
            status = "Overweight";
            className = "overweight"; // Class targets Red styling
            rowId = "row-overweight";
        } else {
            status = "Obesity";
            className = "obese"; // Class targets Red styling
            rowId = "row-obese";
        }

        // Show the results box, apply specific background color, and populate data strings
        resultDiv.style.display = "block";
        resultDiv.className = `result-box ${className}`;
        
        // Quick ternary operator to clean up displayed string text capitalization
        let genderText = gender === "male" ? "Male" : "Female";
        resultDiv.innerHTML = `Your BMI is ${bmi} (${status})<br><small>${genderText}, ${age} years old</small>`;

        // Clear out any structural 'active-row' styles from previous executions
        document.querySelectorAll('#bmiTable tbody tr').forEach(row => {
            row.classList.remove('active-row');
        });

        // Apply distinct highlighted borders onto the specific calculated table row matching index
        if (rowId) {
            document.getElementById(rowId).classList.add('active-row');
        }
    }
</script>

<a href="norsk,kalkulator.html"> norsk</a>
This was the page created 2-11-2026 ,11:00 CET

</body>
</html>
