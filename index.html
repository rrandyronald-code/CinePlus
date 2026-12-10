/* =========================================================
   CinePlus - main.js
   T04: Buscador / filtro de géneros
   T05: Validación del formulario de inicio de sesión
   ========================================================= */

document.addEventListener("DOMContentLoaded", function () {
    iniciarBuscador();
    iniciarLogin();
});

/* ---------------------------------------------------------
   T04 - FUNCIONALIDAD 1: BUSCADOR DE GÉNEROS
   Evento: "input" sobre el campo #buscar-genero.
   Resultado: oculta/muestra las tarjetas .genero, actualiza
   el contador y muestra un mensaje si no hay coincidencias.
   --------------------------------------------------------- */

// Quita tildes y mayúsculas: "Acción" y "accion" se consideran iguales
function normalizar(texto) {
    return texto
        .toLowerCase()
        .normalize("NFD")
        .replace(/[\u0300-\u036f]/g, "")
        .trim();
}

function iniciarBuscador() {
    var campo = document.getElementById("buscar-genero");
    var botonLimpiar = document.getElementById("limpiar-busqueda");

    if (!campo) return;

    campo.addEventListener("input", filtrarGeneros);

    botonLimpiar.addEventListener("click", function () {
        campo.value = "";
        filtrarGeneros();
        campo.focus();
    });
}

function filtrarGeneros() {
    var campo = document.getElementById("buscar-genero");
    var botonLimpiar = document.getElementById("limpiar-busqueda");
    var contador = document.getElementById("resultado-busqueda");
    var sinResultados = document.getElementById("sin-resultados");
    var tarjetas = document.querySelectorAll(".genero");

    var termino = normalizar(campo.value);
    var visibles = 0;

    tarjetas.forEach(function (tarjeta) {
        var titulo = tarjeta.querySelector("h3").textContent;
        var descripcion = tarjeta.querySelector("p").textContent;
        var texto = normalizar(titulo + " " + descripcion);

        if (texto.includes(termino)) {
            tarjeta.classList.remove("oculto");
            visibles++;
        } else {
            tarjeta.classList.add("oculto");
        }
    });

    // Botón ✕ solo si hay texto escrito
    botonLimpiar.hidden = campo.value === "";

    // Contador de resultados
    if (termino === "") {
        contador.textContent = "";
    } else {
        contador.textContent = "Mostrando " + visibles + " de " + tarjetas.length + " géneros";
    }

    // Mensaje cuando no hay coincidencias
    if (visibles === 0) {
        sinResultados.textContent = "😕 No encontramos ningún género con \"" + campo.value.trim() + "\". Prueba con otra palabra.";
        sinResultados.hidden = false;
    } else {
        sinResultados.hidden = true;
    }
}

/* ---------------------------------------------------------
   T05 - FUNCIONALIDAD 2: VALIDACIÓN DEL INICIO DE SESIÓN
   Evento: "submit" del formulario #form-login.
   Lee el correo y la contraseña, los valida y muestra
   mensajes de error o de bienvenida.
   --------------------------------------------------------- */

var PATRON_CORREO = /^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/;

function iniciarLogin() {
    var formulario = document.getElementById("form-login");
    if (!formulario) return;

    formulario.addEventListener("submit", validarLogin);

    // Al escribir, se quita el error del campo
    document.getElementById("correo-login").addEventListener("input", function () {
        limpiarError("correo-login", "error-correo");
    });
    document.getElementById("clave-login").addEventListener("input", function () {
        limpiarError("clave-login", "error-clave");
    });
}

function mostrarError(idCampo, idError, mensaje) {
    document.getElementById(idError).textContent = mensaje;
    var campo = document.getElementById(idCampo);
    campo.classList.add("invalido");
    campo.classList.remove("valido");
}

function limpiarError(idCampo, idError) {
    document.getElementById(idError).textContent = "";
    document.getElementById(idCampo).classList.remove("invalido");
    document.getElementById("mensaje-login").className = "mensaje-login";
    document.getElementById("mensaje-login").textContent = "";
}

function marcarValido(idCampo, idError) {
    document.getElementById(idError).textContent = "";
    var campo = document.getElementById(idCampo);
    campo.classList.remove("invalido");
    campo.classList.add("valido");
}

function validarLogin(evento) {
    evento.preventDefault(); // evita que la página se recargue

    var correo = document.getElementById("correo-login").value.trim();
    var clave = document.getElementById("clave-login").value;
    var mensaje = document.getElementById("mensaje-login");
    var caja = document.querySelector(".modal-caja");
    var formularioValido = true;

    // Validación del correo
    if (correo === "") {
        mostrarError("correo-login", "error-correo", "Escribe tu correo electrónico.");
        formularioValido = false;
    } else if (!PATRON_CORREO.test(correo)) {
        mostrarError("correo-login", "error-correo", "El correo no es válido. Ejemplo: nombre@gmail.com");
        formularioValido = false;
    } else {
        marcarValido("correo-login", "error-correo");
    }

    // Validación de la contraseña
    if (clave === "") {
        mostrarError("clave-login", "error-clave", "Escribe tu contraseña.");
        formularioValido = false;
    } else if (clave.length < 6) {
        mostrarError("clave-login", "error-clave", "La contraseña debe tener al menos 6 caracteres.");
        formularioValido = false;
    } else if (!/\d/.test(clave)) {
        mostrarError("clave-login", "error-clave", "La contraseña debe incluir al menos un número.");
        formularioValido = false;
    } else {
        marcarValido("clave-login", "error-clave");
    }

    // Datos incorrectos: se advierte y se detiene la operación
    if (!formularioValido) {
        mensaje.className = "mensaje-login error-msg";
        mensaje.textContent = "❌ Revisa los datos marcados e inténtalo de nuevo.";
        caja.classList.remove("sacudir");
        void caja.offsetWidth; // reinicia la animación
        caja.classList.add("sacudir");
        return;
    }

    // Datos correctos: se muestra el resultado
    var nombre = correo.split("@")[0];
    mensaje.className = "mensaje-login exito-msg";
    mensaje.textContent = "✅ ¡Bienvenido, " + nombre + "! Sesión iniciada correctamente.";

    var botonNav = document.getElementById("btn-login");
    botonNav.textContent = "👤 " + nombre;
    botonNav.classList.add("con-sesion");

    // Cierra la ventana después de 2 segundos
    setTimeout(function () {
        window.location.hash = "#inicio";
        document.getElementById("form-login").reset();
        document.getElementById("correo-login").classList.remove("valido");
        document.getElementById("clave-login").classList.remove("valido");
        mensaje.className = "mensaje-login";
        mensaje.textContent = "";
    }, 2000);
}

