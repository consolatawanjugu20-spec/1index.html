# index.html
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>A Heart For You</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      background-color: #ffe6e8;
      font-family: Arial, sans-serif;
    }

    .heart {
      width: 100px;
      height: 100px;
      background-color: #ff4d6d;
      position: relative;
      transform: rotate(-45deg);
      animation: pulse 1.2s infinite alternate ease-in-out;
      box-shadow: 0 0 40px rgba(255, 77, 109, 0.4);
    }

    .heart::before,
    .heart::after {
      content: "";
      width: 100px;
      height: 100px;
      background-color: #ff4d6d;
      border-radius: 50%;
      position: absolute;
    }

    .heart::before {
      top: -50px;
      left: 0;
    }

    .heart::after {
      left: 50px;
      top: 0;
    }

    @keyframes pulse {
      0% {
        transform: rotate(-45deg) scale(0.8);
      }
      100% {
        transform: rotate(-45deg) scale(1.4);
      }
    }

    p {
      margin-top: 80px;
      color: #590d22;
      font-size: 1.5rem;
      font-weight: bold;
    }
  </style>
</head>
<body>
  <div class="heart"></div>
  <p>Made for you!</p>
</body>
</html>
