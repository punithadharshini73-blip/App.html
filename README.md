<!DOCTYPE html>
<html>
<head>
    <title>Frontend Result App</title>
    <style>
        body {
            font-family: Arial;
            background: #e6f2ff;
            text-align: center;
        }
        .card {
            width: 350px;
            margin: 50px auto;
            background: white;
            padding: 20px;
            border-radius: 10px;
        }
        input {
            width: 90%;
            padding: 8px;
            margin: 8px;
        }
        button {
            padding: 8px 20px;
            background: #0077cc;
            color: white;
            border: none;
            cursor: pointer;
        }
        table {
            width: 100%;
            margin-top: 15px;
            border-collapse: collapse;
        }
        td, th {
            border: 1px solid black;
            padding: 6px;
        }
    </style>
</head>
<body>

<div class="card">
    <h2>Student Result (Frontend)</h2>

    <input type="text" id="name" placeholder="Student Name">
    <input type="number" id="m1" placeholder="Tamil">
    <input type="number" id="m2" placeholder="English">
    <input type="number" id="m3" placeholder="Maths">

    <br>
    <button onclick="calculate()">Calculate</button>

    <div id="result"></div>
</div>

<script>
function calculate() {
    let name = document.getElementById("name").value;
    let m1 = parseInt(document.getElementById("m1").value);
    let m2 = parseInt(document.getElementById("m2").value);
    let m3 = parseInt(document.getElementById("m3").value);

    let total = m1 + m2 + m3;
    let status = (m1>=35 && m2>=35 && m3>=35) ? "PASS" : "FAIL";

    document.getElementById("result").innerHTML = `
        <table>
            <tr><th>Name</th><td>${name}</td></tr>
            <tr><th>Total</th><td>${total}</td></tr>
            <tr><th>Status</th><td>${status}</td></tr>
        </table>
    `;
}
</script>

</body>
</html># App.html
