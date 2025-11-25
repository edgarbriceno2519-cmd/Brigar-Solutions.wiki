Welcome to the Brigar-Solutions wiki!
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Birgar Solutions</title>
  <style>
    body {
      margin: 0;
      font-family: 'Open Sans', sans-serif;
      background-color: #ECF0F1;
      color: #2C3E50;
    }
    header {
      background-color: #2C3E50;
      color: white;
      padding: 15px 30px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    header nav a {
      color: white;
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
    }
    .hero {
      background: url('https://via.placeholder.com/1200x400') no-repeat center center;
      background-size: cover;
      color: white;
      text-align: center;
      padding: 100px 20px;
    }
    .hero h1 {
      font-size: 2.5em;
      margin-bottom: 20px;
    }
    .hero p {
      font-size: 1.2em;
      margin-bottom: 30px;
    }
    .hero button {
      background-color: #3498DB;
      border: none;
      padding: 15px 30px;
      color: white;
      font-size: 1em;
      cursor: pointer;
      border-radius: 5px;
    }
    .services {
      display: flex;
      justify-content: space-around;
      padding: 50px 20px;
      background-color: white;
    }
    .service {
      text-align: center;
      max-width: 250px;
    }
    .form-section {
      padding: 50px 20px;
      background-color: #ECF0F1;
    }
    form {
      max-width: 500px;
      margin: auto;
      display: flex;
      flex-direction: column;
    }
    form input, form textarea, form button {
      margin: 10px 0;
      padding: 10px;
      font-size: 1em;
    }
    form button {
      background-color: #27AE60;
      color: white;
      border: none;
      cursor: pointer;
    }
    footer {
      background-color: #2C3E50;
      color: white;
      text-align: center;
      padding: 20px;
    }
  </style>
</head>
<body>
  <header>
    <div><strong>Birgar Solutions</strong></div>
    <nav>
      <a href="#">Inicio</a>
      <a href="#">Soluciones</a>
      <a href="#">Cotización</a>
      <a href="#">Contacto</a>
    </nav>
  </header>

  <section class="hero">
    <h1>Soluciones accesibles para quienes buscan confianza y flexibilidad</h1>
    <p>Cotiza, compara y adquiere productos de forma clara y directa.<br>En Birgar Solutions, tú decides cómo avanzar.</p>
    <button>Solicita tu cotización ahora</button>
  </section>

  <section class="services">
    <div class="service">
      <h3>🧩 Flexibilidad total</h3>
      <p>Adapta cada solución a tus necesidades.</p>
    </div>
    <div class="service">
      <h3>📦 Productos confiables</h3>
      <p>Accede a un catálogo seguro y actualizado.</p>
    </div>
    <div class="service">
      <h3>📊 Cotizaciones claras</h3>
      <p>Transparencia en cada propuesta.</p>
    </div>
  </section>

  <section class="form-section">
    <h2>Solicita tu cotización</h2>
    <form>
      <input type="text" placeholder="Nombre" required>
      <input type="email" placeholder="Correo" required>
      <input type="tel" placeholder="Teléfono" required>
      <textarea placeholder="Producto/Servicio requerido" required></textarea>
      <button type="submit">Enviar solicitud</button>
    </form>
  </section>

  <footer>
    <p>© 2025 Birgar Solutions | Contacto: info@birgar.com | Tel: +52 81 0000 0000</p>
  </footer>
</body>
</html>