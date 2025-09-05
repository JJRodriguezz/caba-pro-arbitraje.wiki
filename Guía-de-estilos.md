# GUIA DE ESTILO - CABA PRO

## 1. Formato de Código

### 1.1 Estándar de Formato
El código debe seguir Google Java Format automáticamente aplicado por Spotless.

**Configuración obligatoria**: Google Java Format con Spotless Maven Plugin
- 2 espacios de indentación (no tabs)
- Máximo 100 caracteres por línea
- Formato automático en build

### 1.2 Espaciado y Llaves
Las llaves y espacios deben seguir el estilo Google consistentemente.

**Regla**: Llaves de apertura en la misma línea, espacios alrededor de operadores
```java
// ✔ Correcto
public String crear() {
  if (condicion == true) {
    return "resultado";
  }
}

// ✘ Incorrecto
public String crear(){
    if(condicion==true)
    {
        return "resultado";
    }
}
```

## 2. Documentación Obligatoria

### 2.1 Headers de Archivo Estándares
Todos los archivos Java deben incluir el header corporativo completo.

**Plantilla obligatoria**:
```java
/**
 * Archivo: [NombreArchivo.java]
 * Autores: Autores.Archivo
 * Fecha última modificación: [DD.MM.YYYY]
 * Descripción: [Propósito específico del archivo]
 * Proyecto: CABA Pro - Sistema de Gestión Integral de Arbitraje
 */
```

### 2.2 Comentarios Descriptivos
Los comentarios deben explicar el "por qué", no el "qué" del código.

**Regla**: Comentarios en español para secciones lógicas
```java
// Validaciones de datos de entrada
validarDatos(dto);

// Crear usuario asociado al árbitro
Usuario usuario = crearUsuario(dto);
```

## 3. Organización de Imports

### 3.1 Orden Específico de Imports
Los imports deben seguir un orden específico con separación clara.

**Orden obligatorio**:
1. Java estándar (java.*)
2. Librerías externas
3. Spring Framework
4. Proyecto local

```java
// 1. Java estándar
import java.util.List;
import java.time.LocalDateTime;

// 2. Librerías externas
import org.slf4j.Logger;

// 3. Spring
import org.springframework.stereotype.Service;

// 4. Proyecto local
import com.caba.caba_pro.models.Arbitro;
```

### 3.2 Imports Específicos
Prohibido usar imports con wildcard (*).

**Regla**: Imports específicos para mejor legibilidad
```java
// ✔ Correcto
import java.util.List;
import java.util.Optional;

// ✘ Incorrecto
import java.util.*;
```

## 4. Estructura de Clases

### 4.1 Orden de Elementos en Clases
Los elementos de las clases deben seguir un orden específico para consistencia.

**Orden obligatorio**:
```java
public class Arbitro {
  // 1. Constantes estáticas
  private static final String ROLE_DEFAULT = "USER";
  
  // 2. Variables de instancia
  private Long id;
  private String nombre;
  
  // 3. Constructores
  public Arbitro() {}
  
  // 4. Métodos públicos
  public String getNombre() { return nombre; }
  
  // 5. Métodos privados
  private void validarDatos() { }
}
```

### 4.2 Declaración de Variables
Una variable por línea con nombres descriptivos.

**Regla**: Variables cerca de su uso, inicializadas cuando sea posible
```java
// ✔ Correcto
String numeroIdentificacion = dto.getNumero();
LocalDateTime fechaActual = LocalDateTime.now();

// ✘ Incorrecto
String num, fecha; // Múltiples en una línea
String data; // Nombre genérico
```

## 5. Anotaciones

### 5.1 Formato de Anotaciones
Las anotaciones deben ir en líneas separadas para mejor legibilidad.

**Regla**: Una anotación por línea, agrupadas lógicamente
```java
// ✔ Correcto
@Entity
@Table(name = "arbitros")
public class Arbitro {

  @NotBlank(message = "Obligatorio")
  @Size(min = 2, max = 50)
  @Column(nullable = false)
  private String nombre;
}

// ✘ Incorrecto
@Entity @Table(name = "arbitros") public class Arbitro {
  @NotBlank @Size(min = 2) private String nombre;
}
```

## 6. Nombres Descriptivos

### 6.1 Variables con Propósito Claro
Las variables deben indicar claramente su propósito y contenido.

**Regla**: Nombres completos, no abreviaciones
```java
// ✔ Correcto - Descriptivos
String numeroIdentificacion;
LocalDateTime fechaCreacion;
List<Arbitro> arbitrosActivos;
Boolean estadoActivo;

// ✘ Incorrecto - Genéricos/Abreviados
String data;
LocalDateTime time;
List<Arbitro> list;
Boolean flag;
```

### 6.2 Métodos con Verbos de Acción
Los métodos deben usar verbos que describan claramente la acción realizada.

**Regla**: Verbos específicos en español para acciones del dominio
```java
// ✔ Correcto - Verbos específicos
public Arbitro buscarPorId(Long id) { }
public void validarCredenciales(String username) { }
public List<Arbitro> filtrarPorEspecialidad(Especialidad tipo) { }
public void activarArbitro(Long id) { }

// ✘ Incorrecto - Verbos genéricos
public Arbitro get(Long id) { }
public void check(String username) { }
public List<Arbitro> filter(String tipo) { }
public void change(Long id) { }
```

## 7. Comentarios y Secciones

### 7.1 Organización por Secciones
Agrupar métodos relacionados con comentarios de sección.

**Regla**: Comentarios de sección para agrupar funcionalidad relacionada
```java
public class ArbitroService {
  
  // Métodos de consulta
  public List<Arbitro> buscarTodos() { }
  public Arbitro buscarPorId(Long id) { }
  
  // Métodos de creación y actualización
  public Arbitro crear(ArbitroDto dto) { }
  public Arbitro actualizar(Long id, ArbitroDto dto) { }
  
  // Métodos de validación privados
  private void validarDatos(ArbitroDto dto) { }
  private void validarEmail(String email) { }
}
```

### 7.2 Comentarios Inline
Usar comentarios inline para explicar lógica compleja o decisiones de negocio.

**Regla**: Explicar el "por qué", no el "qué"
```java
public Arbitro crear(ArbitroDto dto) {
    // Validar que no exista otro árbitro con el mismo email
    if (repository.existsByEmail(dto.getEmail())) {
        throw new BusinessException("Email ya registrado");
    }
    
    // Crear usuario con rol de árbitro para autenticación
    Usuario usuario = crearUsuarioArbitro(dto);
    
    return repository.save(arbitro);
}
```