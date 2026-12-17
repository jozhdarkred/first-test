<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Hi</title>
  <style>
    body {
      background-color: black;
      color: red;
      font-family: Arial, sans-serif;
      position: relative;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
      overflow: hidden;
    }

    .hi {
      font-size: 25vw;
      font-weight: bold;
    }

    .corner {
      position: absolute;
      color: red;
      font-size: 1rem;
      font-weight: normal;
      padding: 16px;
    }

    .top-left {
      top: 0;
      left: 0;
    }

    .top-right {
      top: 0;
      right: 0;
    }

    .bottom-left {
      bottom: 0;
      left: 0;
    }

    .bottom-right {
      bottom: 0;
      right: 0;
    }
  </style>
</head>
<body>
  <div class="corner top-left">merry Christmas</div>
  <div class="corner top-right">merry Christmas</div>
  <div class="hi">Hi</div>
  <div class="corner bottom-left">merry Christmas</div>
  <div class="corner bottom-right">merry Christmas</div>
</body>
</html>
