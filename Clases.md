# celda

## Descripción 

Representa una celda en el tablero.

## Atributos:

- char c_[4]: Un array que contiene cuatro caracteres.

## Métodos

- celda(char a, char b, char c, char d): Constructor que inicializa los caracteres de la celda.
- void mostrar() const: Imprime los caracteres de la celda.

# Ficha

## Descripción

 Representa una ficha de juego.

## Atributos

- string color: Color de la ficha.

## Métodos

- Ficha(const string& color): Constructor que inicializa la ficha con un color.
- void mostrar() const: Imprime el color de la ficha.

# Jugador

## Descripción

Representa a un jugador en el juego.

## Atributos

- string nombre: Nombre del jugador.
- string color: Color asociado al jugador.

## Métodos

- Jugador(const string& nombre, const string& color): Constructor que inicializa el jugador con nombre y color.
- void mostrar() const: Imprime el nombre y color del jugador.

# Juego

## Descripción

Clase que maneja la lógica del juego y la interacción con los jugadores.

## Atributos

- vector<Jugador> jugadores: Lista de jugadores en el juego.

## Métodos

- void iniciar(): Solicita el número de jugadores (2-4), sus nombres y colores únicos.
- void mostrarJugadores() const: Imprime la lista de jugadores.

# tablero

## Descripción

Clase que representa el tablero del juego.

## Atributos

- int guia[11]: Arreglo que define la estructura del tablero.
- string rotulo[11]: Rótulos para etiquetar las filas del tablero.
- vector<vector<celda>> ptr: Matriz de celdas del tablero.
- vector<Ficha> fichas: Fichas del juego.
- vector<Ficha> pilares: Pilares del tablero.

## Métodos

- tablero(): Constructor que inicializa el tablero y las fichas.
- void mostrar() const: Muestra el tablero en la consola.