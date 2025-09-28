# Tarea Dev Junior - Ruuf

## 🎯 Objetivo

El objetivo de este ejercicio es poder entender tus habilidades como programador/a, la forma en que planteas un problema, cómo los resuelves y finalmente cómo comunicas tu forma de razonar y resultados.

## 🛠️ Problema

El problema a resolver consiste en encontrar la máxima cantidad de rectángulos de dimensiones "a" y "b" (paneles solares) que caben dentro de un rectángulo de dimensiones "x" e "y" (techo).

## 🚀 Cómo Empezar

### Opción 1: Solución en TypeScript
```bash
cd typescript
npm install
npm start
```

### Opción 2: Solución en Python
```bash
cd python
python3 main.py
```

## ✅ Casos de Prueba

Tu solución debe pasar los siguientes casos de prueba:
- Paneles 1x2 y techo 2x4 ⇒ Caben 4
- Paneles 1x2 y techo 3x5 ⇒ Caben 7
- Paneles 2x2 y techo 1x10 ⇒ Caben 0

---

## 📝 Tu Solución

Calcular cuántos paneles caben en el techo implica calcular cuánta área del panel (ancho x alto) cabe dentro del área del techo, que se calcula de la misma
manera. Hay que tener cuidado nada más con que un panel que tenga dimensiones que superen las del techo, aunque tenga menor área que este, no va a caber.

---

## 💰 Bonus (Opcional)

Si completaste alguno de los ejercicios bonus, explica tu solución aquí:

Para implementar la solución para el techo triangular se pide el tamaño de la base y la altura del triángulo, de tal forma que se pueda calcular su área
y revisar cuántos paneles caben. Por supuesto, también hay que tener cuidado con que las dimensiones del panel no superen la base y la altura del triángulo;
de lo contrario, ninguno cabrá.

También se puede dar las dimensiones del triángulo, la altura se puede calcular a través de Pitagoras c:

### Bonus Implementado
*[Indica cuál bonus implementaste: Opción 1 (techo triangular) o Opción 2 (rectángulos superpuestos)]*

Opción 1

### Explicación del Bonus
*[Explica cómo adaptaste tu algoritmo para resolver el bonus]*

Solo se cambia el cálculo del área del techo y la dimensión que se pide de este (base y altura)

---

## 🤔 Supuestos y Decisiones

*[Si tuviste que tomar algún supuesto o decisión de diseño, explícalo aquí]*

Se usa el supuesto de que se pasa la altura para el caso de los triángulos; como se explica en la solución, de no ser así de todas maneras se puede calcular.
