# 🌐 NetNexus Ultra - Sistema Integral de Gestión de Red y Facturación

Sistema de escritorio empresarial desarrollado en **Java** para la administración de clientes, control de acceso de red, facturación automatizada, pasarela de pagos y sistema de calificaciones de servicio.

---

## 🚀 Características del Sistema

- **Gestión de Usuarios y Clientes**: Registro, autenticación segura, roles de usuario y perfilamiento de clientes de telecomunicaciones.
- **Módulo de Facturación y Pagos**: Emisión de facturas electrónicas, cálculo de tarifas base, recargos y procesamiento seguro de tarjetas y métodos de pago.
- **Control de Ubicaciones y Cobertura**: Registro geográfico de clientes y puntos de acceso de red para diagnóstico de cobertura.
- **Sistema de Calificaciones y Soporte**: Módulo de feedback y calificación de calidad de servicio para atención al cliente.
- **Persistencia Relacional Robusta**: Base de datos SQL relacional con integridad referencial y procedimientos de consulta optimizados.

---

## 📂 Arquitectura del Repositorio

El proyecto ha sido estructurado siguiendo buenas prácticas de ingeniería de software:

```text
NetNexus-Ultra/
├── src/                      # Código fuente de la aplicación en Java
├── libraries/                # Librerías y controladores JDBC (.jar)
├── database/                 # Recursos de base de datos
│   ├── schema/               # Esquema oficial consolidado (NetNexus_Ultra_FINAL.sql)
│   └── migrations/           # Scripts de evolución, datos de prueba y parches
├── docs/                     # Documentación técnica
│   ├── guides/               # Guías de configuración, integración e instalación
│   └── troubleshooting/      # Historial de soluciones a errores y notas de compilación
├── scripts/                  # Scripts de compilación y ejecución rápida (.bat)
├── tests/                    # Clases de prueba unitaria e integración
├── nbproject/ & build.xml    # Configuración de compilación Apache Ant / NetBeans
└── README.md                 # Documentación principal
```

---

## 🛠️ Requisitos del Sistema

- **Java Development Kit (JDK)**: Versión 8 o superior (recomendado JDK 11 / 17).
- **Gestor de Base de Datos**: MySQL 8.0+ o MariaDB 10.4+.
- **IDE Recomendado**: Apache NetBeans, IntelliJ IDEA o VS Code con el paquete de extensiones de Java.

---

## 💻 Instalación y Puesta en Marcha

### 1. Clonar el repositorio
```bash
git clone https://github.com/iabedont/NetNexus-Ultra.git
cd NetNexus-Ultra
```

### 2. Configurar la Base de Datos
1. Inicia tu servidor local de MySQL (por ejemplo, mediante XAMPP o servicio nativo).
2. Abre tu cliente SQL favorito (MySQL Workbench, phpMyAdmin o terminal) y ejecuta el script principal ubicado en:
   ```text
   database/schema/NetNexus_Ultra_FINAL_SIN_ERRORES.sql
   ```
3. Verifica las credenciales de conexión en la clase de conexión JDBC dentro de `src/`.

### 3. Compilación y Ejecución
- **Desde NetBeans**: Abre el proyecto (`File -> Open Project`) y presiona `F6` (Run Project).
- **Desde terminal con Ant**:
  ```bash
  ant compile
  ant run
  ```
- **Con scripts directos**: Ejecuta `scripts/compile_and_run.bat`.

---

## 🏛️ Contexto Académico

- **Desarrollador**: Andrés Bedón
- **Institución**: Universidad Técnica del Norte (Ibarra, Ecuador)
- **Facultad**: Ingeniería en Ciencias Aplicadas (FICA)
