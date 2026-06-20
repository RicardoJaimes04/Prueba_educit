# Prueba_educit

## TAREA 1 – Corrección de estilos (CSS)

El bug consiste en un error en la tipografía del botón "primary", decía "primery", además centré todo para que se viera mejor: 

```css
.btn-primary {
    background-color: #0056b3;
    color: white;
    padding: 10px 15px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    margin-bottom: 20px;
}
```

---

## TAREA 2 – Corrección de visualización de datos

Había un error a la hora de mostrar los datos, ya que llamaba a la propiedad "fullname" y "emailAdress" las cuales no existen en el JSON, por ende
los objetos de la lista no lo reconocen y no los muestran.

```javascript
div.innerHTML = `<strong>${user.name}</strong> - ${user.email}`;
```

---

## TAREA 3 – Corrección de lógica SQL

Aquí el error era que en la parte de VALUES se debe ingresar los valores que van a ser insertados con su respectivo tipo de dato, en ese caso texto, 
por lo que en la consulta inicial no cumplía con esto, además de que solo pasaba un parametro.

Consulta inicial:

```sql
INSERT INTO estudiantes (nombre, correo) VALUES (userName);
```

Corrección aplicada:

```sql
INSERT INTO estudiantes (nombre, correo)
VALUES ('Ricardo Jaimes', 'svensson2714@gmail.com');
```

---

## TAREA 4 – Nueva funcionalidad: filtrado de usuarios

En la Tarea 4 agregué una una función `filterUser()` que trae los datos de busqueda de unos campos de texto nuevos y que se ejecuta en la función inicial `loadUsers()`
donde ayuda a filtrar por los campos obtenidos y devuelve la listra filtrada para que continue el proceso de la función inicial y la lista sea mostrada al usuario.

```
```




