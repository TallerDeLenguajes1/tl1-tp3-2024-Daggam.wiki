# Memoria estática vs Memoria dinámica

Cuando declaramos variables en cualquier lenguaje de programación, lo que estamos haciendo es un uso de memoria, por lo que es necesario conocer lo básico y fundamental sobre esta, más en lenguajes sin recolector de basura (Garbage Collector).

Así que, vayamos a los fundamentos.

## STACK y HEAP. Capa general de memoria.

Cuando un programa es ejecutado, todos los datos se dirigen a la memoria RAM, que a su vez está seccionada en varias partes. Este modelo se conoce como Capa General de Memoria (General Memory Layout).

La parte interesante es el **STACK** y el **HEAP**.

El STACK es la memoria que ha sido reservada para aquellos datos que tienen un espacio de memoria definido. Es decir, no va a cambiar bajo ningún concepto. Es lo que generalmente llamamos **MEMORIA ESTÁTICA**.

Un ejemplo de esto en código sería crear una variable entera en **C**. En el proceso de compilación, el tamaño reservado para esta variable sería de 4 bytes.

Ahora bien, esto es suficiente para generar programas sencillos. Sin embargo, cuando queremos que el usuario ingrese n cantidades de datos...

### ¿Cómo le decimos al compilador que, de manera estática, nos reserve n cantidad de memoria?

No es posible hacer algo como esto, le estamos pidiendo algo variable, algo que el usuario ingresaría y se definiría en tiempo de ejecución, no en tiempo de compilación.

Por lo que necesitamos encontrar una forma de reservar memoria en tiempo de ejecución.

Aquí es donde viene el **HEAP**. El HEAP es memoria reservada en tiempo de ejecución y que utilizamos para este tipo de situaciones. Esto es, **MEMORIA DINÁMICA**.

Si bien esto soluciona el problema que la memoria estática no puede, trae consigo un pequeño gran problema: **LIBERAR MEMORIA**.

Cada vez que reservamos memoria dinámica, cuando esta no se utiliza, la tenemos que liberar. Si no lo hacemos, estaríamos haciendo un uso ineficiente (y a la postre, desastroso) de la memoria, más si estamos llevando a cabo un proyecto grande. Por lo que debemos tomar nota de aquellas variables que hacen uso de la memoria dinámica.

Existen lenguajes de programación que tienen sus administradores de memoria propios, conocidos como recolectores de basura (Garbage Collectors) que realizan esta tarea por el programador.

## En conclusión...

Cada una tiene sus ventajas y desventajas, en unas se debe estar más atento que en otras, pero al final del camino, se utilizan ambas para realizar nuestros programas.

