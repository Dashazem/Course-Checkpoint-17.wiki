## ¿Qué significa CRUD?

CRUD son las cuatro operaciones básicas que se pueden realizar sobre una base de datos: **Create, Read, Update y Delete**. Estas acciones son fundamentales en el manejo de datos y se utilizan en casi todas las aplicaciones que interactúan con bases de datos.

1. **Create (Crear)**: Esta operación permite agregar nuevos registros a una base de datos.
2. **Read (Leer)**: Consiste en recuperar o consultar datos existentes para visualizarlos o utilizarlos en la aplicación.
3. **Update (Actualizar)**: Esta acción permite modificar datos ya existentes en la base de datos.
4. **Delete (Eliminar)**: Se usa para borrar registros que ya no son necesarios.

**Beneficios de CRUD:**

- _Estructura clara_: Al seguir este modelo, las operaciones sobre datos se organizan de manera lógica, lo que facilita su implementación y comprensión.
- _Facilidad de uso_: Las interfaces que siguen el modelo CRUD suelen ser intuitivas, lo que permite a los usuarios interactuar con los datos sin complicaciones innecesarias.
- _Mantenimiento simple_: Dado que las operaciones están bien definidas, realizar mantenimiento y actualización del sistema se convierte en una tarea más sencilla.
- _Escalabilidad_: CRUD se puede adaptar fácilmente a sistemas más complejos sin perder su estructura.

**Cuándo se utiliza:**
Se utiliza en la mayoría de las aplicaciones que requieren el manejo de datos, como: **Aplicaciones web** (para la gestión de usuarios, publicaciones, comentarios, etc.); **APIs** (implementar operaciones CRUD para permitir la manipulación de datos por parte de los usuarios); **Sistemas de gestión** (como software para la administración de inventarios, registro de clientes, etc.).

**Por qué se utiliza:**
Se utiliza porque es un modelo sencillo y eficaz para crear aplicaciones que pueden interactuar con bases de datos. El uso de CRUD ayuda a estandarizar cómo se manipulan los datos, lo que mejora la colaboración entre equipos. Además, permite a los usuarios finales realizar acciones comunes de manera rápida y sin complicaciones.

## ¿Qué es un operador ternario?

Un operador ternario es una forma concisa de realizar una evaluación condicional en programación. Se utiliza para decidir entre dos valores basados en una condición, todo en una sola expresión. Su sintaxis general es:

```plaintext
condición ? valor_si_verdadero : valor_si_falso
``` 
**Beneficios:**
- Permite escribir código más corto y fácil de leer en comparación con una declaración `if-else` tradicional.
- Puede hacer que el código sea más legible al visualizar rápidamente la condición y los resultados asociados.
- Reduce la cantidad de líneas de código, especialmente útil para asignaciones simples.

**Cuándo se utiliza:**
Se utiliza cuando quieres hacer una evaluación sencilla que requiera decidir entre dos valores. Es más apropiado para condiciones simples y cuando los resultados son fácilmente comprensibles.

**Por qué se utiliza:**
Se utiliza porqu es eficiente en la expresión de condiciones. Facilita la escritura y comprensión de código en situaciones donde la lógica es clara y no requiere la estructura más detallada de un bloque `if-else`. Pero si la condición es compleja o implica múltiples decisiones, es mejor usar un bloque `if-else` tradicional para mantener la claridad del código.

**Ejemplo:**
```jsx
import React, { Component } from 'react';

export default class DynamicTitle extends Component {
  constructor() {
    super();

    this.state={
      title: ""
    };

    this.handleTitleUpdate = this.handleTitleUpdate.bind(this);
  }

  handleTitleUpdate(event) {
    this.setState({
      [event.target.name]: event.target.value
    });
  }

  render() {
    return (
      <div>
        <input 
          type="text"
          name="title"
          placeholder="Title"
          value={this.state.title}
          onChange={this.handleTitleUpdate}
        />

        {this.state.title ? <h1>{this.state.title}</h1> : null}    
      </div>
    );
  }
}
```
**En este ejemplo**:

   - `DynamicTitle` - es un componente de clase de React que maneja el estado del título a través de `this.state`.
   - Método `handleTitleUpdate` se utiliza para actualizar el estado del componente cada vez que el usuario escribe en el campo de entrada. Se utiliza `setState` para actualizar el valor de `title` basado en el valor actual del campo de entrada.
   - La expresión `this.state.title ? <h1>{this.state.title}</h1> : null` revisa el valor de `this.state.title`:
     - **Condición**: Si `this.state.title` tiene un valor (es decir, no es una cadena vacía), se ejecuta la parte del verdadero (`<h1>{this.state.title}</h1>`). Esto renderiza un encabezado `<h1>` que mostrará el texto ingresado por el usuario.
     - **Valor falso**: Si `this.state.title` está vacío, se ejecuta la parte del falso (`null`), lo que significa que no se renderiza nada.


## ¿Qué tipo de solicitud de API hacemos cuando queremos eliminar datos?

Cuando queremos eliminar datos a través de una API, hacemos una solicitud del tipo HTTP **DELETE**. Este método se utiliza para solicitar que el servidor elimine un recurso específico identificado por una URL.

**Beneficios de usar solicitudes DELETE:**

- Utilizar el método DELETE simplifica el manejo de las operaciones de eliminación, ya que es una convención bien establecida en la arquitectura REST.
   
- Al usar este método, queda claro para cualquier desarrollador que el objetivo de la solicitud es eliminar un recurso, lo que mejora la legibilidad y el mantenimiento del código.

- Permite al cliente eliminar datos sin necesidad de enviar datos adicionales, como el cuerpo de la solicitud. La identificación del recurso (por ejemplo, mediante su ID) en la URL es suficiente.

**Cuándo se utiliza**: 
Las solicitudes DELETE se utilizan cuando existe la necesidad de eliminar un recurso de un sistema. Esto puede incluir eliminar un registro de base de datos, eliminar un archivo o eliminar algún otro tipo de información en una aplicación web.

**Por qué se utiliza**: 
Se utiliza para mantener la integridad de los datos y asegurar que un sistema solo tenga los recursos que son relevantes y necesarios. También ayuda a, por ejemplo, liberar espacio en una base de datos o eliminar información obsoleta.

Las solicitudes DELETE son una parte fundamental de la manipulación de datos en APIs REST para mantener aplicaciones limpias y eficientes.

**Ejemplo Básico**
```jsx
import axios from 'axios';

// URL del recurso que deseas eliminar
const url = 'https://api.ejemplo.com/recurso/123';

// Realizando la solicitud DELETE
axios.delete(url)
  .then(response => {
    console.log('Recurso eliminado:', response.data);
    // Aquí se puede actualizar el estado o realizar otras acciones
  })
  .catch(error => {
    console.log('Error al eliminar el recurso:', error);
    // Manejar el error según sea necesario, por ejemplo, mostrar un mensaje al usuario
  });
```
En este ejemplo, se está eliminando el recurso con el ID 123 en la API de un ejemplo, y se manejan tanto la respuesta exitosa como el posible error.

## ¿Qué tipo de solicitud de API hacemos cuando queremos actualizar los datos?

Cuando queremos actualizar datos mediante una API, normalmente hacemos una solicitud de tipo **PUT** o **PATCH**. La diferencia principal entre estos métodos es que **PUT** se utiliza para reemplazar completamente un recurso con nuevos datos, mientras que **PATCH** se usa para hacer cambios parciales en un recurso existente.

**Beneficios de Usar Solicitudes de Actualización:**

- _Manejo de Datos Dinámicos_: Nos permite modificar la información de manera efectiva y en tiempo real, ideal para aplicaciones interactivas.
- _Sincronización_: Mantiene los datos de la aplicación en sincronía con la fuente de datos externa.
- _Eficiencia_: Actualizar solo los campos necesarios (con **PATCH**) puede ser más eficiente que enviar toda la información del recurso (con **PUT**).

**Cuándo se utiliza**: 
Se utiliza cuando necesitamos cambiar información ya existente en una base de datos o servicio, como cambiar el estado de una tarea, actualizar un perfil de usuario, etc.

**Por qué se utiliza**: Es esencial para garantizar que los datos presentados al usuario son precisos y están actualizados, lo que mejora la experiencia del usuario y la funcionalidad de la aplicación.

**Ejemplo Básico**
```jsx
import axios from 'axios';

const url = 'https://api.ejemplo.com/usuario/123';
const datosActualizados = {
  nombre: 'Dasha',
  email: 'dasha@gmail.com'
};

axios.patch(url, datosActualizados)
  .then(response => {
    console.log('Datos actualizados:', response.data);
    // Aquí se puede actualizar el estado o realizar otras acciones
  })
  .catch(error => {
    console.log('Error al actualizar:', error);
    // Manejar el error según sea necesario, por ejemplo, mostrar un mensaje al usuario
  });

```
En este ejemplo, se realiza una solicitud PATCH a la URL especificada para actualizar los datos de un usuario, enviando el nuevo nombre y correo electrónico en el cuerpo de la solicitud.

## ¿Qué es el código dinámico?

El código dinámico se refiere a la capacidad de generar o modificar código de forma programática en tiempo de ejecución. En el contexto de aplicaciones web, esto significa que puedes crear o cambiar componentes, funciones o lógica de la aplicación de manera más flexible y adaptativa. En React esto puede incluir la carga asíncrona de componentes, el uso de rutas dinámicas, o incluso la modificación de la estructura del componente en tiempo de ejecución,  es decir, que los componentes se pueden modificar en función del estado o propiedades (props) que tienen. 

**Beneficios del Código Dinámico:**

- Permite adaptar la interfaz de usuario y la lógica de la aplicación basándose en datos que pueden cambiar en tiempo real, como el contenido de una API.
- Puedes crear componentes y funciones que se comporten de manera similar en diferentes contextos, reduciendo la duplicación de código.
- Cuando se cambia la lógica en un lugar, los cambios se reflejan en todas partes donde se utiliza ese código, facilitando la actualización y el mantenimiento.

**Cuándo y Por qué se utiliza:**

- En aplicaciones donde los datos pueden cambiar con frecuencia, como aplicaciones de búsqueda o redes sociales, el código dinámico permite que la interfaz se actualice sin recargar la página.
  
- Cuando la presentación de la interfaz depende de la interacción del usuario o de condiciones específicas (por ejemplo, lógica basada en roles de usuario).

- Cuando se trabaja con contenido que proviene de fuentes externas, como APIs, donde el formato o contenido exacto no se conoce de antemano.

El código dinámico permite a los desarrolladores crear aplicaciones más adaptables y eficientes, mejorando la experiencia del usuario y facilitando el mantenimiento del código. 


