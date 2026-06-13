<!DOCTYPE html>
<html lang="en">

<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Motor and Adapter Selection Calculations</title>

<style>
body{
    font-family: Arial, sans-serif;
    margin: 40px;
    line-height: 1.8;
    background:#f5f7fa;
}

.container{
    max-width:1000px;
    margin:auto;
    background:white;
    padding:30px;
    border-radius:10px;
    box-shadow:0 0 10px rgba(0,0,0,0.1);
}

h1,h2,h3{
    color:#1f4e79;
}

.calc{
    background:#eef6ff;
    padding:15px;
    border-left:5px solid #1f4e79;
    margin:15px 0;
}

table{
    width:100%;
    border-collapse:collapse;
    margin-top:20px;
}

table,th,td{
    border:1px solid #ccc;
}

th{
    background:#1f4e79;
    color:white;
    padding:10px;
}

td{
    padding:10px;
}

.result{
    background:#dff0d8;
    padding:15px;
    border-left:5px solid green;
    margin-top:20px;
}

.formula{
    font-weight:bold;
    color:#c0392b;
}
</style>
</head>

<body>

<div class="container">

<h1>Motor and Adapter Selection</h1>

<p>
This section presents the power requirement calculations for the Smart Snacks Mixing Machine
and the selection of suitable power adapters.
</p>

<hr>

<h2> 5V Adapter Calculation</h2>

<h3>ESP32 DevKit V1</h3>

<div class="calc">
<p class="formula">P = V × I</p>
<p>P = 5V × 0.25A</p>
<p><b>P = 1.25W</b></p>
</div>

<h3>Six 2-Channel Relay Modules</h3>

<div class="calc">
<p>Total Relay Channels = 6 × 2 = 12 Channels</p>

<p>Current per Relay = 0.08A</p>

<p class="formula">I = 12 × 0.08</p>
<p><b>I = 0.96A</b></p>

<p class="formula">P = V × I</p>
<p>P = 5 × 0.96</p>
<p><b>P = 4.80W</b></p>
</div>

<h3>Total 5V Power Requirement</h3>

<div class="calc">
<p class="formula">Ptotal = PESP32 + Prelay</p>
<p>Ptotal = 1.25 + 4.80</p>
<p><b>Ptotal = 6.05W</b></p>

<p class="formula">I = P / V</p>
<p>I = 6.05 / 5</p>
<p><b>I = 1.21A</b></p>

<p>Selected Current (with safety margin) = <b>2A</b></p>
</div>

<div class="result">
<b>Selected Adapter:</b> 5V 2A DC Adapter
</div>

<hr>

<h2> 12V Adapter Calculation</h2>

<h3>Hopper Motors (4 × 100 RPM)</h3>

<div class="calc">
<p>I = 4 × 0.60A = <b>2.40A</b></p>
<p>P = 12 × 2.40 = <b>28.80W</b></p>
</div>

<h3>Mixing Motor (1 × 150 RPM)</h3>

<div class="calc">
<p>I = <b>0.60A</b></p>
<p>P = 12 × 0.60 = <b>7.20W</b></p>
</div>

<h3>Dispensing Motor (1 × 100 RPM)</h3>

<div class="calc">
<p>I = <b>0.60A</b></p>
<p>P = 12 × 0.60 = <b>7.20W</b></p>
</div>

<h3>Total 12V Power Requirement</h3>

<div class="calc">
<p>Itotal = 2.40 + 0.60 + 0.60</p>
<p><b>Itotal = 3.60A</b></p>

<p>Ptotal = 28.80 + 7.20 + 7.20</p>
<p><b>Ptotal = 43.20W</b></p>

<p>Selected Current (with startup margin) = <b>5A</b></p>
</div>

<div class="result">
<b>Selected Adapter:</b> 12V 5A DC Adapter
</div>

<hr>

<h2> Final Selection Summary</h2>

<table>
<tr>
<th>Component</th>
<th>Specification</th>
<th>Quantity</th>
</tr>

<tr>
<td>ESP32 DevKit V1</td>
<td>Controller</td>
<td>1</td>
</tr>

<tr>
<td>2-Channel Relay Module</td>
<td>Relay Board</td>
<td>6</td>
</tr>

<tr>
<td>Hopper Motors</td>
<td>12V DC Geared Motor (100 RPM)</td>
<td>4</td>
</tr>

<tr>
<td>Mixing Motor</td>
<td>12V DC Geared Motor (150 RPM)</td>
<td>1</td>
</tr>

<tr>
<td>Dispensing Motor</td>
<td>12V DC Geared Motor (100 RPM)</td>
<td>1</td>
</tr>

<tr>
<td>Control Supply</td>
<td>5V 2A DC Adapter</td>
<td>1</td>
</tr>

<tr>
<td>Motor Supply</td>
<td>12V 5A DC Adapter</td>
<td>1</td>
</tr>
</table>

<hr>

<h2>Conclusion</h2>

<div class="result">
<p>ESP32 Power = <b>1.25W</b></p>
<p>Relay Module Power = <b>4.80W</b></p>
<p>Total 5V Power = <b>6.05W</b></p>
<p>Required 5V Current = <b>1.21A</b></p>
<p>Selected Adapter = <b>5V 2A</b></p>

<p>Total Motor Current = <b>3.60A</b></p>
<p>Total Motor Power = <b>43.20W</b></p>
<p>Selected Adapter = <b>12V 5A</b></p>

<h3>Final Selection</h3>

<p><b>Control Supply = 5V 2A DC Adapter</b></p>
<p><b>Motor Supply = 12V 5A DC Adapter</b></p>
</div>

</div>

</body>
</html>