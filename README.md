# Examen1Back2

Proyecto de Backend II desarrollado en **Spring Boot** con conexión a **MySQL**.

## 1) Corrección de la capa de modelos
- Se agregaron las anotaciones `@Entity`, `@Id`, `@GeneratedValue`.
    - Se corrigieron los atributos y sus tipos de datos.
    - Se establecieron relaciones entre entidades:
        - `Usuario` ↔ `Docente` (OneToOne)
        - `Docente` ↔ `Curso` (OneToMany, ManyToOne). 

    **CAMBIOS REALIZADOS**
   - Error: @Entit escrito en la línea 7.
   Explicación: Anotación mal escrita, no reconocida por JPA.
   Solución: corregir a @Entity.

   - Error: @Colun escrito en la línea 11 y 15.
   Explicación: Error de ortografía en la anotación @Column.
   Solución: cambiar a @Column.

   - Error: @GeneratedValue(strategy = GenerationType.) incompleto en la línea 10.
   Explicación: faltaba definir la estrategia de generación de ID.
   Solución: usar GenerationType.IDENTITY.

   - Error: Uso de TipoUsuario sin estar definido (línea 25 y siguientes).
   Explicación: se hacía referencia a una clase inexistente.
   Solución: crear el archivo TipoUsuario.java como un enum con valores:


     

## 2) Listado de errores corregidos con explicación

### Usuario.java
- **`@Entit` mal escrito (l. 7)**  
  *Causa:* JPA no reconoce la anotación.  
  *Solución:* `@Entity`.

- **`@GeneratedValue(strategy = GenerationType.)` incompleto (l. 10)**  
  *Causa:* faltaba la estrategia de generación.  
  *Solución:* `@GeneratedValue(strategy = GenerationType.IDENTITY)`.

- **`@Colun` mal escrito (l. 11 y 15)**  
  *Causa:* error ortográfico.  
  *Solución:* `@Column(...)`.

- **Uso de `TipoUsuario` sin definición (l. 25+)**  
  *Causa:* referencia a un tipo inexistente.  
  *Solución:* crear `enum TipoUsuario { ADMIN, DOCENTE, ESTUDIANTE }` y anotar el campo con `@Enumerated(EnumType.STRING)`.

### Docente.java
- **`@Entit` mal escrito**  
  *Causa:* la clase no se registraba como entidad.  
  *Solución:* `@Entity`.

- **Falta de `@Id` en la clave primaria**  
  *Causa:* JPA requiere identificador.  
  *Solución:* agregar `@Id` junto con `@GeneratedValue(IDENTITY)`.

- **Relación con Usuario y Cursos**  
  *Causa:* posibles inconsistencia de mapeo.  
  *Solución:*  
  `@OneToOne` con `@JoinColumn(name="fk_usuario", referencedColumnName="id_usuario")` y  
  `@OneToMany(mappedBy="docente")` (coincidiendo con el lado `@ManyToOne` en `Curso`).

### Curso.java
- **Anotaciones abreviadas/incorrectas (`@I`, `@Ge`) y faltas de sintaxis**  
  *Causa:* errores de escritura y faltó el `;` en atributos.  
  *Solución:*
  ```java
  @Entity
  public class Curso {
      @Id
      @GeneratedValue(strategy = GenerationType.IDENTITY)
      private Integer id;

      @Column(nullable=false)
      private String nombre;

      @ManyToOne
      @JoinColumn(name="fk_docente", referencedColumnName="id")
      private Docente docente;
  }

## 4) Recomendaciones para evitar errores similares

- **Ortografía en anotaciones JPA**  
  Verificar siempre que estén bien escritas (`@Entity`, `@Column`, `@Id`, etc.).  
  Un error de una sola letra hace que la clase no se reconozca.