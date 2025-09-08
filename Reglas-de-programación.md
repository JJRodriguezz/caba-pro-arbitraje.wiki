# REGLAS DE PROGRAMACIÓN - CABA PRO

## 1. Arquitectura del Sistema

### 1.1 Estructura de Capas Obligatoria
El sistema debe seguir una arquitectura por capas donde cada capa tiene una responsabilidad específica y bien definida.

**Controllers**: Solo manejan peticiones HTTP, delegando la lógica al Service
```java
// ✔ Correcto - Solo maneja HTTP
@GetMapping
public String listar(Model model) {
    model.addAttribute("arbitros", arbitroService.buscarTodos());
    return "admin/arbitros";
}
```

**Services**: Contienen toda la lógica de negocio y validaciones
```java
// ✔ Correcto - Lógica de negocio completa
public Arbitro crear(ArbitroDto dto) {
    validarDatos(dto);
    return repository.save(mapear(dto));
}
```

**Repositories**: Solo operaciones de acceso a datos
```java
// ✔ Correcto - Solo datos
List<Arbitro> findByActivoTrue();
```

### 1.2 Flujo de Dependencias Estricto
Las dependencias deben fluir en una sola dirección sin saltarse capas.

**Regla**: Controller → Service → Repository → Database
```java
// ✔ Correcto
Controller → Service → Repository

// ✘ PROHIBIDO - Saltarse capas
Controller → Repository
```

## 2. Nomenclatura Obligatoria

### 2.1 Convención de Clases
Todas las clases deben usar PascalCase con sufijos descriptivos según su responsabilidad.

**Regla**: `[Entidad][Responsabilidad]`
```java
// ✔ Correcto
ArbitroController, ArbitroService, ArbitroRepository, ArbitroDto

// ✘ Incorrecto
arbitrocontroller, ArbitroCtrl, Arbitro_Service
```

### 2.2 Métodos Descriptivos Obligatorios
Los métodos deben describir claramente su acción usando verbos en español.

**Regla**: Usar verbos que indiquen la acción específica
```java
// ✔ Correcto - Verbos descriptivos
buscarPorId(), crearArbitro(), validarDatos(), actualizarEstado()

// ✘ Incorrecto - Verbos genéricos
find(), save(), check(), update()
```

### 2.3 Variables con Propósito Claro
Las variables deben tener nombres completos que indiquen su propósito específico.

**Regla**: No usar abreviaciones ni nombres genéricos
```java
// ✔ Correcto
String numeroIdentificacion;
LocalDateTime fechaCreacion;

// ✘ Incorrecto
String numId;
LocalDateTime created;
String data;
```

## 3. Validaciones Obligatorias

### 3.1 Validaciones en DTOs
Todos los DTOs deben incluir validaciones de Bean Validation con mensajes en español.

**Regla**: Validar formato y obligatoriedad en DTOs
```java
@NotBlank(message = "El nombre es obligatorio")
@Size(min = 2, max = 50, message = "Entre 2 y 50 caracteres")
@Email(message = "Formato de email inválido")
private String email;
```

### 3.2 Validaciones de Negocio en Services
Toda lógica de validación de negocio debe estar en la capa de servicios.

**Regla**: Validar reglas de negocio antes de persistir
```java
if (repository.existsByEmail(email)) {
    throw new BusinessException("Ya existe un usuario con ese email");
}
```

## 4. Seguridad Obligatoria

### 4.1 Control de Acceso por Roles
Todos los endpoints deben tener control de acceso definido.

**Regla**: Usar @PreAuthorize en controllers que requieran permisos específicos
```java
@PreAuthorize("hasRole('ADMIN')")
public class ArbitroController { }
```

### 4.2 Encriptación de Contraseñas
Todas las contraseñas deben ser encriptadas antes de almacenarse.

**Regla**: Usar BCryptPasswordEncoder para encriptar contraseñas
```java
String passwordEncriptada = passwordEncoder.encode(passwordTextoPlano);
```

## 5. Persistencia y Base de Datos

### 5.1 Entidades JPA Completas
Todas las entidades deben tener validaciones y constraints apropiados.

**Regla**: Usar anotaciones JPA con validaciones de BD
```java
@Entity
@Table(name = "arbitros")
public class Arbitro {
    @Column(unique = true, nullable = false)
    @NotBlank(message = "Email obligatorio")
    private String email;
}
```

### 5.2 Métodos de Repository Descriptivos
Los métodos de repository deben seguir las convenciones de Spring Data.

**Regla**: Usar nombres que Spring Data pueda interpretar automáticamente
```java
// ✔ Correcto - Spring Data entiende automáticamente
List<Arbitro> findByActivoTrue();
boolean existsByEmail(String email);

// ✘ Incorrecto - Genéricos
List<Arbitro> getActive();
boolean exists(String data);
```

### 5.3 Soft Delete Obligatorio
Usar eliminación lógica en lugar de física para mantener integridad referencial.

**Regla**: Usar campo `activo` para soft delete
```java
public void eliminar(Long id) {
    arbitro.setActivo(false); // No usar repository.delete()
}
```

## 6. Transacciones Obligatorias

### 6.1 Transacciones en Services
Todos los services deben manejar transacciones apropiadamente.

**Regla**: @Transactional a nivel de clase, readOnly para consultas
```java
@Service
@Transactional
public class ArbitroService {
    
    @Transactional(readOnly = true)
    public List<Arbitro> buscar() { }
    
    public Arbitro crear() { } // Usa @Transactional de clase
}
```

## 7. Manejo de Errores Obligatorio

### 7.1 Excepciones Personalizadas
Crear excepciones específicas del dominio para errores de negocio.

**Regla**: Usar BusinessException para errores de lógica de negocio
```java
public class BusinessException extends RuntimeException {
    public BusinessException(String message) {
        super(message);
    }
}
```

### 7.2 Logging Obligatorio
Implementar logging en puntos críticos del sistema.

**Regla**: Logger por clase, logging en creación, errores y operaciones críticas
```java
private static final Logger logger = LoggerFactory.getLogger(ArbitroService.class);

logger.info("Creando árbitro: {}", username);
logger.error("Error al crear árbitro: {}", e.getMessage(), e);
```

## 8. Control de Versiones

### 8.1 Mensajes de Commit Estándares
Usar Conventional Commits con prefijos específicos y mensajes descriptivos.

**Regla**: `tipo: descripción clara en español`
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

### 8.2 Agrupación Lógica de Cambios
Agrupar archivos relacionados en commits que representen una funcionalidad completa o grupos de archivos del mismo tipo.

**Regla**: Un commit por funcionalidad completa o por grupos de tipos de archivos, no por cada archivo individual (solo archivos individuales en caso de solo hacer un cambio a un solo archivo de una carpeta)
```bash
# ✔ Correcto - Funcionalidad completa o grupo
git add models/ services/ controllers/
git commit -m "feat: implementar gestión completa de árbitros"

git add templates
git commit -m "Style: agregar vistas de arbitros y login"

git add controllers
git commit -m "feat: agregar controller de arbitro y admin"

git add arbitro.java
git commit -m "fix: arreglar problema del get del nombre del arbitro"

# ✘ Incorrecto - Commits fragmentados
git commit -m "add ArbitroService.java"
git commit -m "add ArbitroController.java"
git commit -m "add arbitro-dashboard.html"
git commit -m "add admin-dashboard.html"
```

---

