# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.


# 2. Cuestionario de React

# .1. Diferencia entre un componente presentacional y un componente de página

**Componente presentacional**

* Se enfoca en **mostrar UI**.
* No maneja lógica compleja.
* Recibe datos mediante **props**.
* Es reutilizable.

**Ejemplo en tu proyecto: `AnimalCard.jsx`**

* Muestra la foto, nombre y tipo del animal.
* No hace peticiones ni maneja estados globales.

```jsx
// src/components/AnimalCard.jsx
function AnimalCard({ name, type, image }) {
  return (
    <div className="card">
      <img src={image} />
      <h3>{name}</h3>
      <p>{type}</p>
    </div>
  );
}
```


**Componente de página**

* Representa una **vista completa**.
* Maneja **estados, efectos, peticiones a API**.
* Coordina qué componentes presentacionales se renderizan.

**Ejemplo: `AnimalsPage.jsx`**

```jsx
// src/pages/AnimalsPage.jsx
function AnimalsPage() {
  const [animals, setAnimals] = useState([]);

  useEffect(() => {
    getAnimals().then(data => setAnimals(data));
  }, []);

  return (
    <div>
      <h1>Lista de Animales</h1>
      {animals.map(a => <AnimalCard key={a.id} {...a} />)}
    </div>
  );
}
```


# 2. ¿Para qué se utiliza `useState` en el proyecto? Menciona dos estados y su función.

`useState` sirve para **almacenar valores que cambian en el tiempo** y que deben actualizar la interfaz.

Ejemplos reales del proyecto:

**a) `animals`**

```jsx
const [animals, setAnimals] = useState([]);
```

* Guarda la lista de animales que viene de MockAPI.
* Se actualiza cuando se cargan o eliminan datos.

**b) `loading`**

```jsx
const [loading, setLoading] = useState(true);
```

* Indica si la página está esperando una respuesta de la API.
* Permite mostrar un *spinner* o mensaje de “Cargando…”.

---

# 3. ¿Cómo se usa `useEffect` para cargar datos desde MockAPI al inicio?

Flujo completo:

1. Cuando el componente de página se renderiza por primera vez.
2. `useEffect` se ejecuta gracias a su dependencia vacía `[]`.
3. Llama a la función de la API (por ejemplo `getAnimals()`).
4. Mientras llega la respuesta, `loading` se mantiene en `true`.
5. Cuando la respuesta llega:

   * Se guarda la data en el estado (`setAnimals(data)`).
   * Se cambia `loading` a `false`.
6. La interfaz se actualiza con los nuevos datos.

Código:

```jsx
useEffect(() => {
  setLoading(true);
  getAnimals()
    .then(data => setAnimals(data))
    .catch(() => setError(true))
    .finally(() => setLoading(false));
}, []);
```

---

# 4. ¿Cómo maneja el proyecto los estados de loading, error y lista vacía?

| Estado          | ¿Cuándo ocurre?                       | ¿Qué ve el usuario?                                   |
| --------------- | ------------------------------------- | ----------------------------------------------------- |
| **loading**     | Mientras llega la respuesta de la API | Mensaje o spinner: *Cargando animales…*               |
| **error**       | Si la API falla                       | Mensaje de error: *No se pudo cargar la información.* |
| **lista vacía** | La API responde pero no hay datos     | Mensaje: *No hay animales registrados.*               |

Ejemplo:

```jsx
if (loading) return <p>Cargando...</p>;
if (error) return <p>Error al cargar los datos.</p>;
if (animals.length === 0) return <p>No hay animales.</p>;
```

---

# 5. ¿Qué significa que un formulario sea controlado en React?

Un formulario controlado es aquel donde **React maneja el valor de cada campo** mediante estados.

* Cada `<input>` tiene su valor en un `useState`.
* Cada cambio se controla con `onChange`.

Ejemplo con tu formulario:

```jsx
const [name, setName] = useState("");

<input
  value={name}
  onChange={(e) => setName(e.target.value)}
/>
```

**Ventaja:**

* Permite validar, limpiar, sincronizar y enviar datos con precisión.

---

# 6. ¿Por qué es buena práctica separar la lógica en archivos como `animalsApi.js`?

Porque:

# Mejora la organización

Los componentes no mezclan UI con lógica de datos.

# Facilita el mantenimiento

Cambias la API en un archivo y no en todos los componentes.

# Evita duplicación

La función `getAnimals()` se usa en varios lugares.

# Facilita pruebas

Puedes testear `animalsApi.js` sin depender del componente.

Ejemplo:

```js
// src/services/animalsApi.js
export async function getAnimals() {
  const res = await fetch(url);
  return res.json();
}
```

---

# 7. ¿Qué hace que `AnimalCard` sea reutilizable?

* Recibe datos mediante **props**.
* No depende de la API.
* No maneja estados globales.
* Es un componente puramente visual.

Ejemplo de uso en otro contexto:

```jsx
<AnimalCard 
  name="Firulais"
  type="Perro"
  image="foto.png"
/>
```

O en otra app:

* Tarjeta de **productos**
* Tarjeta de **usuarios**
* Tarjeta de **cursos**

Solo cambiarías los textos y las props.

---

# 8. Elementos del proyecto que contribuyen a la accesibilidad

**a) Etiquetas semánticas (`<main>`, `<header>`, `<button>`)**

* Ayudan a que lectores de pantalla entiendan la estructura.

**b) Texto alternativo en imágenes (`alt=""`)**

* Permite interpretar las imágenes a personas con discapacidad visual.

**c) Mensajes claros en estados (loading, error)**

* Evitan que la pantalla quede vacía sin explicación.

---

# 9. Antes de agregar una funcionalidad nueva, ¿qué pasos debes pensar según la filosofía de React?

1. **¿Qué datos necesito?**
   Ej.: una lista, un formulario, un contador.

2. **¿Qué estado debe existir?**
   Ej.: `isOpen`, `data`, `selectedId`.

3. **¿Dónde debe vivir ese estado?**

   * En el componente padre.
   * En el componente de página.
   * En un contexto.

4. **¿Qué componentes deben compartir la información?**

5. **¿Qué parte es lógica y qué parte es UI?**
   Separar servicios, hooks y componentes.


# 10. ¿Qué conceptos de React aprendidos podrías reutilizar en otra aplicación?

1. **useState** — Manejo de estados y actualización de UI.
2. **useEffect** — Cargar datos o ejecutar efectos laterales.
3. **Componentización** — Separar la app en piezas reutilizables.
4. **Props** — Enviar información entre componentes.
5. **Servicios externos** — Consumir APIs como MockAPI.
6. **Formularios controlados** — Manejo de inputs y validaciones.
7. **Manejo de estados UI** (loading, error, empty) — En cualquier aplicación.


# 3. Actividades prácticas

# Actividad 1: Modificar y explicar un estado
Cambia el valor inicial de un estado existente (ej.: loading, animals, typeFilter).
Observa qué sucede en la interfaz al cargar la aplicación.
Explica qué estado modificaste, qué cambió visualmente y cómo se relaciona con el renderizado.

# explicaion  

Antes: loading = true hace que el componente renderice la UI de carga (spinner o texto “Cargando…”). React muestra ese bloque hasta que la petición termina ysetLoading(false) se llama.

Ahora: loading = false desde inicio provoca que el componente no muestre el spinner y pase directamente a evaluar error, animals.length, o renderizar la lista. Visualmente verás la lista (o el estado vacío/error) sin la pantalla de carga.

// antes
const [loading, setLoading] = useState(true);

// ahora
const [loading, setLoading] = useState(false);

# Actividad 2: Agregar un filtro nuevo
Analiza cómo funcionan los filtros actuales.
Crea un nuevo filtro (por edad, peso, etc.).
Agrega un control nuevo en la interfaz.
Ajusta la lógica de filtrado.
Explica dónde agregaste el estado, cómo cambia la lógica y cómo afecta la lista.

# explicacion

Agregué el estado weightFilter.
El usuario puede filtrar animales por peso mínimo.
La lista ahora se reduce según el valor ingresado.
La lógica filtra los datos antes del renderizado.

