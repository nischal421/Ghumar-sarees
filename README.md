<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ghumar Sarees - Appointment Booking</title>

<style>
body{
    font-family: Arial, sans-serif;
    background: #fdf5f8;
    margin: 0;
}

.header{
    background: #8b004b;
    color: white;
    text-align: center;
    padding: 25px;
}

.header h1{
    margin: 0;
    font-size: 36px;
}

.container{
    max-width: 500px;
    margin: 30px auto;
    background: white;
    padding: 25px;
    border-radius: 12px;
    box-shadow: 0 0 15px rgba(0,0,0,0.15);
}

h2{
    text-align: center;
    color: #8b004b;
}

label{
    display: block;
    margin-top: 15px;
    font-weight: bold;
}

input, select{
    width: 100%;
    padding: 10px;
    margin-top: 5px;
    border: 1px solid #ccc;
    border-radius: 6px;
}

button{
    width: 100%;
    background: #8b004b;
    color: white;
    padding: 12px;
    border: none;
    border-radius: 6px;
    margin-top: 20px;
    font-size: 16px;
    cursor: pointer;
}

button:hover{
    background: #6d003a;
}

.success{
    color: green;
    text-align: center;
    margin-top: 15px;
    display: none;
}
</style>
</head>

<body>

<div class="header">
    <h1> GHUMAR SAREES </h1>
    <p>Premium Sarees • Suits • Lehengas</p>
</div>

<div class="container">
    <h2>Book Appointment</h2>

    <form id="bookingForm">

        <label>Customer Name</label>
        <input type="text" required>

        <label>Mobile Number</label>
        <input type="tel" required>

        <label>What would you like to see?</label>
        <select required>
            <option value="">Select Category</option>
            <option>Saree</option>
            <option>Suit</option>
            <option>Lehenga</option>
        </select>

        <label>Price Range</label>
        <select required>
            <option value="">Select Price Range</option>
            <option>₹1,000 - ₹5,000</option>
            <option>₹5,000 - ₹10,000</option>
            <option>₹10,000 - ₹25,000</option>
            <option>₹25,000 - ₹50,000</option>
            <option>Above ₹50,000</option>
        </select>

        <label>Preferred Timing</label>
        <input type="time" required>

        <button type="submit">Book Appointment</button>

        <div class="success" id="msg">
            Appointment Booked Successfully!
        </div>

    </form>
</div>

<script>
document.getElementById("bookingForm").addEventListener("submit", function(e){
    e.preventDefault();
    document.getElementById("msg").style.display = "block";
});
</script>

</body>
</html>