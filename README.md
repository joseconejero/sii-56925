# Sistemas Informáticos Industriales

---

## 📖 Descripción

Este repositorio contiene el trabajo realizado en las prácticas de la asignatura **Sistemas Informáticos Industriales**, cuyo objetivo es introducir el desarrollo de aplicaciones para sistemas informáticos industriales, con especial énfasis en el lenguaje C/C++ y el sistema operativo Linux.

A lo largo de las cinco prácticas se parte de un juego de tenis sencillo y se va ampliando hasta convertirlo en una aplicación distribuida, formada por varios programas que se comunican entre sí.

---

## 🧭 Resumen de las prácticas

| Práctica | Tema principal | Idea clave |
|---|---|---|
| 1 | El juego y las herramientas | Programar, compilar y versionar |
| 2 | Logger | Comunicar procesos con tuberías (FIFO) |
| 3 | Bot | Compartir memoria entre procesos |
| 4 | Cliente y servidor | Dividir el programa y usar hilos |
| 5 | Sockets | Comunicar por red, con varios clientes |

---

## 🎾 Práctica 1: el juego y las herramientas de trabajo

**Qué se hizo.** Se preparó el entorno de trabajo en Linux (compilador, CMake, librerías gráficas y Git) y se completó el juego de tenis dándole movimiento a las raquetas, de modo que se desplazan en vertical al pulsar las teclas correspondientes.

**Qué se aprendió.** El ciclo básico de un proyecto: escribir el código, compilarlo con CMake, guardar los cambios con Git y evitar subir al repositorio los archivos generados al compilar.

---

## 📝 Práctica 2: el logger y las tuberías

**Qué se hizo.** Se creó un segundo programa, el **logger**, que recibe desde el juego un aviso cada vez que un jugador marca un punto y lo escribe por pantalla, indicando quién anotó y cuántos puntos lleva. La partida termina cuando un jugador llega a 3 puntos, y entonces se cierran también el juego y el logger.

**Qué se aprendió.** Qué es una **tubería con nombre (FIFO)**: un canal por el que un proceso escribe y otro lee. También que hay que arrancar los programas en el orden adecuado, porque el que lee debe estar esperando antes de que el otro empiece a escribir.

---

## 🤖 Práctica 3: el bot y la memoria compartida

**Qué se hizo.** Se desarrolló el **bot**, un programa que controla de forma automática la raqueta del jugador 1. El juego le pasa la posición de la pelota y de la raqueta, y el bot decide si debe subir, bajar o quedarse quieto, con una comprobación cada pocas milésimas de segundo.

**Qué se aprendió.** Cómo dos procesos pueden intercambiar datos a través de un **fichero proyectado en memoria**: ambos ven la misma zona de memoria, de manera que lo que escribe uno lo lee el otro al instante, sin enviarse mensajes.

---

## 🖥️ Práctica 4: cliente, servidor e hilos

**Qué se hizo.** El programa del juego se dividió en dos: el **servidor**, que calcula la partida y manda las posiciones, y el **cliente**, que dibuja lo que recibe y envía las teclas pulsadas. Así, las dos ventanas muestran siempre lo mismo. El logger quedó conectado al servidor y el bot al cliente, y la comunicación entre ambos se hizo con dos tuberías, una en cada sentido.

**Qué se aprendió.** A repartir las responsabilidades de una aplicación entre varios programas y a usar **hilos**: el servidor necesita un hilo aparte que esté siempre atento a las teclas del cliente, para que esa espera no detenga el resto del juego.

---

## 🌐 Práctica 5: sockets y varios jugadores

**Qué se hizo.** Se sustituyeron las tuberías entre cliente y servidor por **sockets**, de forma que ahora pueden estar en ordenadores distintos conectados por red. El cliente pide un nombre al arrancar y se lo envía al servidor, que lo muestra por pantalla. Después se amplió el servidor para aceptar **varios clientes a la vez**, cada uno controlando una raqueta distinta, con un hilo para atender las conexiones nuevas y otro por cada jugador conectado.

**Qué se aprendió.** Cómo se establece una conexión entre dos máquinas (el servidor espera y el cliente se conecta a su dirección y puerto) y cómo atender a varios clientes de forma concurrente sin que unos bloqueen a otros.

---

## ▶️ Orden de ejecución

Para probar la versión final, cada programa se lanza en su propia terminal y en este orden:

1. **logger**, que debe estar esperando antes que nadie.
2. **servidor**, que abre la partida y se queda a la espera de jugadores.
3. **cliente**, que pide el nombre y se conecta al servidor.
4. **bot**, que debe arrancar después del cliente, porque usa la memoria que este crea.

Para jugar en pareja, uno ejecuta el servidor y el logger, y el otro, el cliente y el bot, usando en ambos la dirección IP del equipo donde corre el servidor.

---

## 🎓 Profesorado

- **David Álvarez**
