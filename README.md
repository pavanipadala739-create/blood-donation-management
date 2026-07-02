<!DOCTYPE html>
<html>
<head>
    <title>Blood Donation Management System</title>
    <style>
        body{
            font-family: Arial, sans-serif;
            background:#f5f5f5;
            margin:0;
            padding:0;
        }

        .header{
            background:red;
            color:white;
            text-align:center;
            padding:20px;
        }

        .container{
            width:80%;
            margin:auto;
            margin-top:20px;
        }

        .form-box{
            background:white;
            padding:20px;
            border-radius:10px;
            box-shadow:0 0 10px gray;
        }

        input,select{
            width:100%;
            padding:10px;
            margin:8px 0;
        }

        button{
            background:red;
            color:white;
            border:none;
            padding:10px 20px;
            cursor:pointer;
            border-radius:5px;
        }

        .card{
            background:white;
            margin-top:15px;
            padding:15px;
            border-left:5px solid red;
            box-shadow:0 0 5px gray;
        }

        h2{
            color:red;
        }
    </style>
</head>
<body>

<div class="header">
    <h1>🩸 Blood Donation Management System</h1>
</div>

<div class="container">

    <div class="form-box">
        <h2>Donor Registration</h2>

        <input type="text" placeholder="Enter Name">
        <input type="number" placeholder="Enter Age">

        <select>
            <option>Select Blood Group</option>
            <option>A+</option>
            <option>A-</option>
            <option>B+</option>
            <option>B-</option>
            <option>AB+</option>
            <option>AB-</option>
            <option>O+</option>
            <option>O-</option>
        </select>

        <input type="text" placeholder="Phone Number">
        <input type="text" placeholder="Address">

        <button>Register Donor</button>
    </div>

    <h2>Registered Donors</h2>

    <div class="card">
        <h3>Ramesh</h3>
        <p>Blood Group: O+</p>
        <p>Phone: 9876543210</p>
        <p>Address: Kakinada</p>
    </div>

    <div class="card">
        <h3>Priya</h3>
        <p>Blood Group: B+</p>
        <p>Phone: 9123456789</p>
        <p>Address: Rajahmundry</p>
    </div>

</div>

</body>
</html> 
