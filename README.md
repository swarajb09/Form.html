<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Stylish HTML Form</title>
  <style>
    /* General Body Styles */
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(135deg, #89f7fe 0%, #66a6ff 100%);
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
    }

    /* Form Container */
    form {
      background: #ffffffcc;
      padding: 30px 40px;
      border-radius: 15px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
      width: 350px;
    }

    h1 {
      text-align: center;
      color: #333;
      margin-bottom: 25px;
    }

    /* Input Fields */
    input[type="text"],
    input[type="tel"],
    input[type="date"],
    select {
      width: 100%;
      padding: 10px 12px;
      margin: 8px 0 20px 0;
      border: 1px solid #ccc;
      border-radius: 8px;
      box-sizing: border-box;
      transition: 0.3s;
    }

    input:focus,
    select:focus {
      border-color: #66a6ff;
      box-shadow: 0 0 5px #66a6ff;
      outline: none;
    }

    /* Radio Buttons */
    .radio-group {
      margin-bottom: 20px;
    }

    .radio-group input {
      margin-right: 8px;
    }

    /* Submit Button */
    button {
      width: 100%;
      background: #66a6ff;
      color: white;
      padding: 12px;
      border: none;
      border-radius: 8px;
      font-size: 16px;
      cursor: pointer;
      transition: 0.3s;
    }

    button:hover {
      background: #89f7fe;
    }

    /* Labels */
    label {
      font-weight: bold;
      color: #333;
    }
  </style>
</head>

<body>
  <form action="/submit.php" method="post">
    <h1>Sign Up Form</h1>

    <div>
      <label for="name">Name</label>
      <input id="name" name="name" type="text" placeholder="Enter your name" required>
    </div>

    <div>
      <label for="phone">Phone</label>
      <input id="phone" name="phone" type="tel" placeholder="Enter your phone" required>
    </div>

    <div>
      <label for="dob">D.O.B</label>
      <input id="dob" name="dob" type="date" required>
    </div>

    <div>
      <label for="gender">Gender</label>
      <select id="gender" name="gender" required>
        <option value="" disabled selected>Select Gender</option>
        <option value="male">Male</option>
        <option value="female">Female</option>
        <option value="other">Other</option>
      </select>
    </div>

    <div class="radio-group">
      <p>Subscription Plan</p>
      <input id="basic" type="radio" name="subscription" value="basic" required>
      <label for="basic">Basic</label><br>

      <input id="premium" type="radio" name="subscription" value="premium">
      <label for="premium">Premium</label><br>

      <input id="vip" type="radio" name="subscription" value="vip">
      <label for="vip">VIP</label>
    </div>

    <button type="submit">Submit</button>
  </form>
</body>

</html>
