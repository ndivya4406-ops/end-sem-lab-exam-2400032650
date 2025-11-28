# end-sem-lab-exam-2400032650
end sem exam lab
<!DOCTYPE html>
<html>
<head>
    <title>Student Registration</title>
    <style>
        .step { display: none; }
        .active { display: block; }

        .container {
            width: 350px;
            margin: auto;
            padding: 20px;
            border: 1px solid #ccc;
            border-radius: 8px;
            font-family: Arial;
        }

        button {
            padding: 10px 15px;
            margin-top: 10px;
        }
    </style>
</head>
<body>

<div class="container">

    <!-- Step 1 - Enter Details -->
    <div id="step1" class="step active">
        <h3>Step 1: Enter Details</h3>
        <label>Name:</label><br>
        <input type="text" id="name" required><br><br>

        <label>Email:</label><br>
        <input type="email" id="email" required><br><br>

        <button onclick="goToSummary()">Next</button>
    </div>

    <!-- Step 2 - Summary -->
    <div id="step2" class="step">
        <h3>Summary</h3>
        <p><strong>Name:</strong> <span id="summaryName"></span></p>
        <p><strong>Email:</strong> <span id="summaryEmail"></span></p>
        
        <button onclick="goBack()">Back</button>
        <button onclick="submitForm()">Submit</button>
    </div>

</div>

<script>
    function goToSummary() {
        let name = document.getElementById("name").value;
        let email = document.getElementById("email").value;

        if(name === "" || email === "") {
            alert("Please fill in all fields.");
            return;
        }

        document.getElementById("summaryName").innerText = name;
        document.getElementById("summaryEmail").innerText = email;

        document.getElementById("step1").classList.remove("active");
        document.getElementById("step2").classList.add("active");
    }

    function goBack() {
        document.getElementById("step2").classList.remove("active");
        document.getElementById("step1").classList.add("active");
    }

    function submitForm() {
        alert("Registration Successful!");
    }
</script>

</body>
</html>
