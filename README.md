<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mi página web</title>
  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      font-family: Arial, sans-serif;
      color: #1f2937;
      background: linear-gradient(135deg, #dbeafe, #f5d0fe);
    }

    main {
      width: min(90%, 520px);
      padding: 40px;
      text-align: center;
      background: white;
      border-radius: 20px;
      box-shadow: 0 12px 35px #1f293733;
    }

    h1 {
      margin-top: 0;
      color: #6d28d9;
    }

    p {
      line-height: 1.6;
    }

    button {
      margin-top: 12px;
      padding: 12px 20px;
      border: 0;
      border-radius: 10px;
      color: white;
      background: #6d28d9;
      font-size: 16px;
      cursor: pointer;
    }

    button:hover {
      background: #5b21b6;
    }
  </style>
</head>
<body>
  <main>
    <h1>¡Hola, mundo!</h1>
    <p>Esta es mi primera página web. Es sencilla, colorida y está hecha con HTML y CSS.</p>
    <button onclick="saludar()">Haz clic aquí</button>
  </main>

  <script>
    function saludar() {
      alert("¡Gracias por visitar mi página!");
    }
  </script>
</body>
</html>
