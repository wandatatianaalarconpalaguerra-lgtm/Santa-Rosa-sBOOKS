<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SANTA ROSA´S BOOKS</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <!-- Header con mensaje de bienvenida y notificaciones -->
  <header>
    <h1>SANTA ROSA´S BOOKS</h1>
    <div id="notificaciones">No hay notificaciones</div>
    <div class="registro-buscador">
      <button id="btnRegistro">REGISTRO</button>
      <input type="text" id="buscador" placeholder="Buscar en la sección..." />
    </div>
  </header>

  <!-- Chat flotante -->
  <div id="chat-container">
    <div id="chat-header">
      <span>Chat de Opiniones</span>
      <button id="toggle-chat">✖</button>
    </div>
    <div id="chat-mensajes"></div>
    <input type="text" id="chat-input" placeholder="Escribe un mensaje..." />
    <button id="chat-send">Enviar</button>
  </div>
  <button id="open-chat">💬</button>

  <!-- Menú principal de materias -->
  <main id="menu-principal">
    <h2>ELIGE LA MATERIA DE TU ELECCIÓN</h2>
    <div class="materias-grid" id="materias-grid">
      <!-- Las 14 materias como botones -->
    </div>
  </main>

  <!-- Contenedor dinámico de submenús y contenido -->
  <section id="contenido"></section>

  <!-- Ventana flotante -->
  <div id="ventana-flotante" class="hidden"></div>

  <!-- Formularios de registro/login -->
  <div id="registro-login" class="hidden">
    <h3>Registro / Login</h3>
    <div id="tipo-usuario">
      <button data-tipo="estudiante">ESTUDIANTE</button>
      <button data-tipo="profesor">PROFESOR/A</button>
      <button data-tipo="administrador">ADMINISTRADOR</button>
    </div>
    <form id="form-registro" class="hidden">
      <input type="text" id="nombre-usuario" placeholder="Nombre de usuario" required />
      <input type="password" id="contrasena" placeholder="Contraseña (si aplica)" />
      <button type="submit">Ingresar</button>
    </form>
  </div>

  <script src="script.js"></script>
</body>
</html>
body {
  font-family: 'Poppins', sans-serif;
  background: linear-gradient(135deg, #042f2e, #01161e);
  color: #e0f7fa;
  margin: 0;
  padding: 0;
  transition: 0.5s ease;
}

header {
  background: rgba(0, 255, 128, 0.15);
  backdrop-filter: blur(10px);
  padding: 15px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 2px solid #00ffff;
}

header .logo {
  display: flex;
  align-items: center;
  gap: 10px;
}

header img {
  width: 80px;
  border-radius: 10px;
}

#buscador {
  padding: 8px 12px;
  border-radius: 20px;
  border: 1px solid #00bcd4;
  background-color: #022c22;
  color: #fff;
  outline: none;
}

#buscador:focus {
  border-color: #00ffff;
  box-shadow: 0 0 10px #00ffff;
}

section {
  margin: 20px;
  text-align: center;
}

button {
  background: linear-gradient(135deg, #00ffcc, #00bcd4);
  border: none;
  color: #01161e;
  padding: 10px 18px;
  border-radius: 12px;
  cursor: pointer;
  margin: 5px;
  font-weight: 600;
  transition: 0.3s ease;
}

button:hover {
  background: #00ffff;
  box-shadow: 0 0 12px #00ffff;
}

.volver-btn {
  position: fixed;
  top: 90px;
  left: 20px;
  background: #00bcd4;
}

.hidden {
  display: none;
}

#notificaciones {
  background: rgba(0, 255, 128, 0.2);
  padding: 10px;
  position: fixed;
  bottom: 0;
  width: 100%;
  text-align: center;
  color: #00ffff;
  font-weight: bold;
}

#ventana-flotante {
  position: fixed;
  top: 20px;
  right: 20px;
  background: rgba(0,255,128,0.15);
  color: #00ffff;
  padding: 15px;
  border-radius: 12px;
  box-shadow: 0 0 10px #00ffff;
  transition: opacity 0.5s ease;
}

#ventana-flotante.hidden {
  opacity: 0;
  pointer-events: none;
}
// Variables globales
let usuario = null;
let rol = null;
let documentos = {}; // Guardar archivos por materia/submenu
let videos = {};
let notificaciones = [];
let subrayados = {}; // Guardar resaltadores por usuario

// Materias
const materias = [
  "Literatura","Ciencias Sociales","Matemáticas","Biología","Física","Química","Inglés",
  "Psicología/Filosofía","Valores, Espiritualidad y Religión","Educación Musical",
  "Educación Física","Artes Plásticas","Técnica Tecnológica","Videos Educativos"
];

// ✅ Submenús por materia (corregido)
const submenus = {
  "Literatura":["Obras","Cuentos","Novelas","Extras"],
  "Ciencias Sociales":["Historia Boliviana","Geografía","Cívica","Historia Universal"],
  "Matemáticas":["Primero","Segundo","Tercero","Cuarto","Quinto","Sexto"],
  "Biología":["Sistemas/Aparatos","Fisiología","Genética","Anatomía","Medio Ambiente/Enfermedades","Áreas Específicas"],
  "Física":["Tercero","Cuarto","Quinto","Sexto"],
  "Química":["Tercero","Cuarto","Quinto","Sexto"],
  "Inglés":["Gramática","Comprensión","Vocabulario"],
  "Psicología/Filosofía":["Filosofía","Psicología","Ética"],
  "Valores, Espiritualidad y Religión":["Primero","Segundo","Tercero","Cuarto","Quinto","Sexto"],
  "Educación Musical":["Primero","Segundo","Tercero","Cuarto","Quinto","Sexto"],
  "Educación Física":["Deportes","Ejercicios","Nutrición"],
  "Artes Plásticas":["Dibujo","Pintura","Teoría"],
  "Técnica Tecnológica":["Técnica Tecnológica general","Sistemas Informáticos","Gastronomía"],
  "Videos Educativos":["Matemáticas","Ciencias","Lengua","Otros"]
};

// Inicializar menú principal
const grid = document.getElementById('materias-grid');
materias.forEach(m => {
  let btn = document.createElement('button');
  btn.textContent = m;
  btn.onclick = () => abrirMateria(m);
  grid.appendChild(btn);
});

// Abrir materia y generar submenús
function abrirMateria(nombre) {
  mostrarVentana(`Bienvenido a ${nombre}`, 2000);
  const cont = document.getElementById('contenido');
  cont.innerHTML = '';
  const submenu = document.createElement('div');
  submenu.className = 'submenu';

  // 🔹 Usa los submenús definidos
  const opciones = submenus[nombre] || ["General"];
  
  opciones.forEach(op => {
    let btn = document.createElement('button');
    btn.textContent = op;
    btn.onclick = () => abrirOpcion(nombre, op);
    submenu.appendChild(btn);
  });
  cont.appendChild(submenu);
}

// Abrir opción y permitir subir/visualizar archivos
function abrirOpcion(materia, opcion) {
  mostrarVentana(`Sección ${opcion}`, 2000);
  const cont = document.getElementById('contenido');
  cont.innerHTML = '';
  
  const lista = document.createElement('div');
  lista.id = 'lista-archivos';

  // Botón subir archivo (solo Profesor/Admin)
  if(rol === 'profesor' || rol === 'administrador') {
    const subir = document.createElement('input');
    subir.type = 'file';
    subir.multiple = true;
    subir.onchange = (e) => subirArchivos(materia, opcion, e.target.files);
    cont.appendChild(subir);

    if(rol === 'administrador') {
      const eliminar = document.createElement('button');
      eliminar.textContent = 'Eliminar archivo';
      eliminar.onclick = () => eliminarArchivo(materia, opcion);
      cont.appendChild(eliminar);
    }
  }

  // Mostrar lista de archivos
  if(!documentos[materia]) documentos[materia] = {};
  if(!documentos[materia][opcion]) documentos[materia][opcion] = [];
  actualizarLista(materia, opcion, lista);
  cont.appendChild(lista);
}

// Subir archivos
function subirArchivos(materia, opcion, files) {
  Array.from(files).forEach(file => {
    documentos[materia][opcion].push(file);
    notificaciones.push(`Nuevo archivo subido: ${file.name}`);
  });
  actualizarLista(materia, opcion, document.getElementById('lista-archivos'));
  actualizarNotificaciones();
}

// Actualizar lista de archivos
function actualizarLista(materia, opcion, cont) {
  cont.innerHTML = '';
  documentos[materia][opcion].forEach((file, i) => {
    const item = document.createElement('div');
    const btn = document.createElement('button');
    btn.textContent = file.name;
    btn.onclick = () => visualizarArchivo(file);
    item.appendChild(btn);
    cont.appendChild(item);
  });
}

// Visualizar archivo
function visualizarArchivo(file) {
  const cont = document.getElementById('contenido');
  cont.innerHTML = `<p>Archivo: ${file.name}</p>`;
  if(file.type.includes('image')) {
    const img = document.createElement('img');
    img.src = URL.createObjectURL(file);
    img.style.maxWidth = '100%';
    cont.appendChild(img);
  } else if(file.type.includes('pdf')) {
    const iframe = document.createElement('iframe');
    iframe.src = URL.createObjectURL(file);
    iframe.width = '100%';
    iframe.height = '400px';
    cont.appendChild(iframe);
  } else if(file.type.includes('video')) {
    const video = document.createElement('video');
    video.src = URL.createObjectURL(file);
    video.controls = true;
    video.width = 400;
    cont.appendChild(video);
  } else {
    const p = document.createElement('p');
    p.textContent = "No se puede previsualizar este tipo de archivo.";
    cont.appendChild(p);
  }
}

// Eliminar archivo
function eliminarArchivo(materia, opcion) {
  if(confirm("Eliminar todos los archivos de esta sección?")) {
    documentos[materia][opcion] = [];
    actualizarLista(materia, opcion, document.getElementById('lista-archivos'));
    notificaciones.push(`Archivos eliminados en ${materia} - ${opcion}`);
    actualizarNotificaciones();
  }
}

// Ventana flotante
function mostrarVentana(mensaje, tiempo=2000) {
  const vent = document.getElementById('ventana-flotante');
  vent.textContent = mensaje;
  vent.classList.remove('hidden');
  setTimeout(() => vent.classList.add('hidden'), tiempo);
}

// Notificaciones
function actualizarNotificaciones() {
  const cont = document.getElementById('notificaciones');
  cont.textContent = notificaciones.slice(-5).join(' | ');
}

// Registro/Login
document.getElementById('btnRegistro').onclick = () => {
  document.getElementById('registro-login').classList.remove('hidden');
};
document.querySelectorAll('#tipo-usuario button').forEach(btn => {
  btn.onclick = () => {
    rol = btn.dataset.tipo;
    document.getElementById('form-registro').classList.remove('hidden');
  };
});
document.getElementById('form-registro').onsubmit = (e) => {
  e.preventDefault();
  usuario = document.getElementById('nombre-usuario').value;
  mostrarVentana(`Bienvenido ${usuario} (${rol})`,2000);
  document.getElementById('registro-login').classList.add('hidden');
};

// Chat
const chatContainer = document.getElementById('chat-container');
document.getElementById('toggle-chat').onclick = () => chatContainer.classList.add('hidden');
document.getElementById('open-chat').onclick = () => chatContainer.classList.remove('hidden');
document.getElementById('chat-send').onclick = () => {
  const input = document.getElementById('chat-input');
  if(input.value.trim() !== '') {
    const msg = document.createElement('div');
    msg.textContent = `${usuario || 'Invitado'}: ${input.value}`;
    document.getElementById('chat-mensajes').appendChild(msg);
    input.value = '';
    document.getElementById('chat-mensajes').scrollTop = document.getElementById('chat-mensajes').scrollHeight;
  }
};
