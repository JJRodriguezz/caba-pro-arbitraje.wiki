# 🛠️ Reglas de Programación - CABA Pro  

Estas reglas definen la **estructura, estándares y buenas prácticas** que todo el equipo debe seguir para mantener el código **limpio, seguro y mantenible**.  

---

## 🏗️ 1. Arquitectura del Sistema  

### 🧩 1.1 Estructura de Capas Obligatoria  
El sistema sigue una arquitectura en capas, cada una con una responsabilidad específica:  

- **Controllers** → Manejan peticiones HTTP y delegan la lógica al Service  
- **Services** → Contienen la lógica de negocio y validaciones  
- **Repositories** → Acceso y persistencia de datos  

```java
// ✔ Correcto - Solo maneja HTTP
@GetMapping
public String listar(Model model) {
    model.addAttribute("arbitros", arbitroService.buscarTodos());
    return "admin/arbitros";
}
````

```java
// ✔ Correcto - Lógica de negocio en Services
public Arbitro crear(ArbitroDto dto) {
    validarDatos(dto);
    return repository.save(mapear(dto));
}
```

---

### 🔄 1.2 Flujo de Dependencias Estricto

El flujo debe ser: **Controller → Service → Repository → Database**

```java
// ✔ Correcto
Controller → Service → Repository

// ✘ Incorrecto
Controller → Repository
```

---

## 🏷️ 2. Nomenclatura Obligatoria

### 🧾 2.1 Convención de Clases

Usar PascalCase con sufijos claros según la responsabilidad:

```java
// ✔ Correcto
ArbitroController, ArbitroService, ArbitroRepository, ArbitroDto

// ✘ Incorrecto
arbitrocontroller, ArbitroCtrl, Arbitro_Service
```

---

### ✍️ 2.2 Métodos Descriptivos

Los métodos deben describir claramente su acción usando verbos en español:

```java
// ✔ Correcto
buscarPorId(), crearArbitro(), validarDatos(), actualizarEstado()

// ✘ Incorrecto
find(), save(), check(), update()
```

---

### 🔤 2.3 Variables con Propósito Claro

Nombres completos y específicos, sin abreviaciones ni genéricos:

```java
// ✔ Correcto
String numeroIdentificacion;
LocalDateTime fechaCreacion;

// ✘ Incorrecto
String numId;
LocalDateTime created;
String data;
```

---

## ✅ 3. Validaciones Obligatorias

### 📦 3.1 Validaciones en DTOs

Todos los DTOs deben incluir validaciones de Bean Validation con mensajes en español:

```java
@NotBlank(message = "El nombre es obligatorio")
@Size(min = 2, max = 50, message = "Entre 2 y 50 caracteres")
@Email(message = "Formato de email inválido")
private String email;
```

---

### 🧠 3.2 Validaciones de Negocio en Services

La lógica de negocio y reglas deben validarse en la capa de servicios:

```java
if (repository.existsByEmail(email)) {
    throw new BusinessException("Ya existe un usuario con ese email");
}
```

---

## 🔒 4. Seguridad Obligatoria

### 🛡️ 4.1 Control de Acceso por Roles

Todos los endpoints deben tener control de acceso definido:

```java
@PreAuthorize("hasRole('ADMIN')")
public class ArbitroController { }
```

---

### 🔐 4.2 Encriptación de Contraseñas

Todas las contraseñas deben almacenarse encriptadas:

```java
String passwordEncriptada = passwordEncoder.encode(passwordTextoPlano);
```

---

## 🗄️ 5. Persistencia y Base de Datos

### 🏛️ 5.1 Entidades JPA Completas

Las entidades deben incluir validaciones y constraints apropiados:

```java
@Entity
@Table(name = "arbitros")
public class Arbitro {
    @Column(unique = true, nullable = false)
    @NotBlank(message = "Email obligatorio")
    private String email;
}
```

---

### 📜 5.2 Métodos de Repository Descriptivos

Usar convenciones de Spring Data para nombres automáticos:

```java
// ✔ Correcto
List<Arbitro> findByActivoTrue();
boolean existsByEmail(String email);

// ✘ Incorrecto
List<Arbitro> getActive();
boolean exists(String data);
```

---

### 🗂️ 5.3 Soft Delete Obligatorio

No borrar registros físicamente, usar un campo lógico `activo`:

```java
public void eliminar(Long id) {
    arbitro.setActivo(false); // No usar repository.delete()
}
```

---

## 🔄 6. Transacciones Obligatorias

### 💾 6.1 Transacciones en Services

Anotar Services con `@Transactional`. Consultas deben ser `readOnly`.

```java
@Service
@Transactional
public class ArbitroService {
    
    @Transactional(readOnly = true)
    public List<Arbitro> buscar() { }
    
    public Arbitro crear() { } // Usa @Transactional de clase
}
```

---

## 🐞 7. Manejo de Errores Obligatorio

### ⚠️ 7.1 Excepciones Personalizadas

Errores de negocio deben usar excepciones específicas:

```java
public class BusinessException extends RuntimeException {
    public BusinessException(String message) {
        super(message);
    }
}
```

---

### 📝 7.2 Logging Obligatorio

Registrar eventos importantes, errores y operaciones críticas:

```java
private static final Logger logger = LoggerFactory.getLogger(ArbitroService.class);

logger.info("Creando árbitro: {}", username);
logger.error("Error al crear árbitro: {}", e.getMessage(), e);
```

---

## 📂 8. Control de Versiones

### 🏷️ 8.1 Mensajes de Commit Estándares

Usar **Conventional Commits** con mensajes claros en español:

```bash
# ✔ Correcto
feat: implementar CRUD completo de árbitros
fix: corregir validación de email duplicado
docs: actualizar documentación de API

# ✘ Incorrecto
cambios
update
fix
```

---

### 📦 8.2 Agrupación Lógica de Cambios

Commits deben representar funcionalidades completas o grupos lógicos de archivos:

```bash
# ✔ Correcto
git add models/ services/ controllers/
git commit -m "feat: implementar gestión completa de árbitros"

git add templates
git commit -m "style: agregar vistas de arbitros y login"

git add arbitro.java
git commit -m "fix: corregir bug en método getNombre()"
```