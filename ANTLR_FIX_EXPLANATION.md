# Fix para el Error de ANTLR ClassNotFoundException

## Problema
```
java.lang.ClassNotFoundException: org.antlr.v4.runtime.misc.ParseCancellationException
```

## Causa Raíz
El error ocurre porque:

1. **Spring Boot 3.5.0** usa **Hibernate 6.x**
2. **Hibernate 6.x** requiere **ANTLR 4.13.0 o superior** para su parser de HQL
3. Tu configuración actual:
   - Excluye ANTLR de múltiples dependencias
   - Fuerza ANTLR 4.9.3 (versión antigua e incompatible)
   - Esto causa que Hibernate no encuentre las clases ANTLR necesarias

## Solución

### Cambios Realizados en build.gradle:

#### 1. **ELIMINADO**: Exclusiones de ANTLR en configurations
```gradle
// ❌ ANTES (INCORRECTO):
configurations {
    configureEach {
        exclude group: 'org.antlr', module: 'antlr4'
        exclude group: 'org.antlr', module: 'antlr4-runtime'
    }
}

// ✅ DESPUÉS (CORRECTO):
configurations {
    configureEach {
        // NO excluir ANTLR - Hibernate 6.x lo necesita
    }
}
```

#### 2. **ELIMINADO**: Force de versión ANTLR 4.9.3
```gradle
// ❌ ANTES (INCORRECTO):
resolutionStrategy {
    force 'org.antlr:antlr4:4.9.3', 'org.antlr:antlr4-runtime:4.9.3'
    eachDependency {
        if (details.requested.group == 'org.antlr') {
            details.useVersion '4.9.3'
        }
    }
}

// ✅ DESPUÉS (CORRECTO):
resolutionStrategy {
    // NO forzar ANTLR - dejar que Spring Boot maneje la versión correcta
}
```

#### 3. **ELIMINADO**: Exclusiones de ANTLR en spring-boot-starter-data-jpa
```gradle
// ❌ ANTES (INCORRECTO):
implementation ('org.springframework.boot:spring-boot-starter-data-jpa') {
    exclude group: 'org.antlr', module: 'antlr4'
    exclude group: 'org.antlr', module: 'antlr4-runtime'
}

// ✅ DESPUÉS (CORRECTO):
implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
```

#### 4. **ELIMINADO**: Exclusiones de ANTLR en Spark y Hadoop
```gradle
// ❌ ANTES (INCORRECTO):
implementation ('org.apache.spark:spark-core_2.12:3.5.0') {
    exclude group: 'org.antlr', module: 'antlr4'
    exclude group: 'org.antlr', module: 'antlr4-runtime'
}

// ✅ DESPUÉS (CORRECTO):
implementation ('org.apache.spark:spark-core_2.12:3.5.0') {
    exclude group: 'org.slf4j', module: 'slf4j-log4j12'
    exclude group: 'log4j', module: 'log4j'
    // NO excluir ANTLR
}
```

#### 5. **ELIMINADO**: Dependencias explícitas de ANTLR 4.9.3
```gradle
// ❌ ANTES (INCORRECTO):
implementation 'org.antlr:antlr4:4.9.3'
implementation 'org.antlr:antlr4-runtime:4.9.3'

// ✅ DESPUÉS (CORRECTO):
// Dejar que Spring Boot gestione la versión correcta automáticamente
```

## Por Qué Funciona

1. **Spring Boot 3.5.0** tiene dependency management que incluye la versión correcta de ANTLR (4.13.0+)
2. **Hibernate 6.x** necesita ANTLR 4.13.0+ para su nuevo parser de HQL
3. Al eliminar las exclusiones y el force, Spring Boot puede gestionar correctamente las dependencias
4. ANTLR 4.13.0+ incluye la clase `ParseCancellationException` que Hibernate necesita

## Versiones Compatibles

| Componente | Versión | ANTLR Requerido |
|------------|---------|-----------------|
| Spring Boot 3.5.0 | ✅ | 4.13.0+ |
| Hibernate 6.x | ✅ | 4.13.0+ |
| ANTLR 4.9.3 | ❌ | Incompatible |
| ANTLR 4.13.0+ | ✅ | Compatible |

## Conflictos Potenciales con Spark

Apache Spark puede traer su propia versión de ANTLR. Si hay conflictos:

### Opción 1: Usar Spark en un ClassLoader separado (recomendado)
```gradle
configurations {
    spark {
        // Configuración separada para Spark
    }
}
```

### Opción 2: Forzar ANTLR 4.13.0+ globalmente
```gradle
configurations.configureEach {
    resolutionStrategy {
        force 'org.antlr:antlr4-runtime:4.13.0'
    }
}
```

### Opción 3: Excluir ANTLR solo de Spark (si causa problemas)
```gradle
implementation ('org.apache.spark:spark-core_2.12:3.5.0') {
    exclude group: 'org.antlr', module: 'antlr4-runtime'
}
// Luego agregar explícitamente la versión correcta
implementation 'org.antlr:antlr4-runtime:4.13.0'
```

## Pasos para Aplicar el Fix

1. **Reemplaza** tu `build.gradle` actual con `build.gradle.fixed`
2. **Limpia** el proyecto:
   ```bash
   gradle clean
   ```
3. **Refresca** las dependencias:
   ```bash
   gradle --refresh-dependencies
   ```
4. **Compila** el proyecto:
   ```bash
   gradle build
   ```
5. **Ejecuta** la aplicación:
   ```bash
   gradle bootRun
   ```

## Verificación

Para verificar que ANTLR está correctamente incluido:

```bash
gradle dependencies --configuration runtimeClasspath | grep antlr
```

Deberías ver algo como:
```
+--- org.antlr:antlr4-runtime:4.13.0
```

## Notas Adicionales

- **NO** excluyas ANTLR de `spring-boot-starter-data-jpa` cuando uses Hibernate 6.x
- **NO** fuerces versiones antiguas de ANTLR (< 4.13.0) con Spring Boot 3.x
- Deja que Spring Boot's dependency management maneje las versiones
- Si necesitas una versión específica, usa `4.13.0` o superior
