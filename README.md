<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>3D Social Icons - White & Blue</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/4.7.0/css/font-awesome.min.css">
  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      padding: 0;
      background: #000; /* Black background */
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: Arial, sans-serif;
    }

    ul {
      display: flex;
      margin: 0;
      padding: 0;
    }

    ul li {
      list-style: none;
      margin: 0 30px;
      position: relative;
      animation: float 4s ease-in-out infinite;
    }

    ul li a {
      display: block;
      width: 90px;
      height: 100px;
      background: #ffffff;
      text-align: center;
      padding-left: 20px;
      transform: rotate(318deg) skew(199deg);
      box-shadow:
        -20px 20px 20px rgba(0, 0, 255, 0.2),
        inset 0 0 10px rgba(0, 102, 255, 0.4);
      position: relative;
      transition: all 0.4s ease-in-out;
    }

    ul li a .fa {
      font-size: 42px;
      color: #007BFF;
      line-height: 100px;
      transition: 0.4s;
      padding-right: 14px;
      text-shadow: 0 0 10px #007BFF;
    }

    ul li a:before {
      content: '';
      position: absolute;
      top: 0;
      left: -20px;
      height: 100%;
      width: 20px;
      background: #e0e0e0;
      transform: skewY(-45deg);
    }

    ul li a:after {
      content: '';
      position: absolute;
      bottom: -20px;
      left: 0;
      height: 20px;
      width: 100%;
      background: #e0e0e0;
      transform: skewX(-45deg);
    }

    ul li a:hover {
      transform: skew(0deg) translateY(-20px) scale(1.08);
      box-shadow:
        0 0 30px #00bfff,
        0 0 60px #00bfff,
        inset 0 0 20px rgba(0, 183, 255, 0.3);
    }

    ul li:hover .fa {
      color: #ffffff;
      transform: scale(1.3);
      text-shadow: 0 0 20px #00bfff;
    }

    /* Floating animation */
    @keyframes float {
      0%   { transform: translateY(0); }
      50%  { transform: translateY(-8px); }
      100% { transform: translateY(0); }
    }

    /* Add blue tones per icon if needed */
    ul li:nth-child(1) a:hover { background: #007BFF; }
    ul li:nth-child(1) a:before,
    ul li:nth-child(1) a:after { background: #0056b3; }

    ul li:nth-child(2) a:hover { background: #00bfff; }
    ul li:nth-child(2) a:before,
    ul li:nth-child(2) a:after { background: #008ecc; }

    ul li:nth-child(3) a:hover { background: #3399ff; }
    ul li:nth-child(3) a:before,
    ul li:nth-child(3) a:after { background: #007acc; }

    ul li:nth-child(4) a:hover { background: #1e90ff; }
    ul li:nth-child(4) a:before,
    ul li:nth-child(4) a:after { background: #0066cc; }
  </style>
</head>
<body>
  <ul>
    <li><a href="https://www.facebook.com/"><i class="fa fa-facebook"></i></a></li>
    <li><a href="https://x.com/i/flow/login"><i class="fa fa-twitter"></i></a></li>
    <li><a href="https://www.google.com/"><i class="fa fa-google-plus"></i></a></li>
    <li><a href="https://www.instagram.com/accounts/login/"><i class="fa fa-instagram"></i></a></li>
  </ul>
</body>
</html>
