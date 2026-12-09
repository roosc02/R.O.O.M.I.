# R.O.O.M.I. | Robot móvil autónomo

**Instituto Tecnológico de Chetumal — Tecnológico Nacional de México**  
**InnovaTecNM 2026 · InnoBótica · Robótica Aplicada · Entornos urbanos y de servicio**

R.O.O.M.I. es un prototipo de vehículo terrestre no tripulado desarrollado como continuación del proyecto R.O.V.E.R. Integra percepción visual RGB-D, percepción tridimensional mediante LiDAR, procesamiento a bordo y control de locomoción para explorar aplicaciones de navegación autónoma en entornos urbanos y de servicio.

## Contenido

- [Descripción y objetivo](#descripción-y-objetivo)
- [Arquitectura del sistema](#arquitectura-del-sistema)
- [Hardware](#hardware)
- [Software](#software)
- [Estado del desarrollo](#estado-del-desarrollo)
- [Organización del repositorio](#organización-del-repositorio)
- [Diagnóstico inicial](#diagnóstico-inicial)
- [Autores y documentación](#autores-y-documentación)

## Descripción y objetivo

El proyecto aborda la necesidad de que una plataforma móvil pueda percibir su entorno, identificar obstáculos y elementos de tránsito, estimar su posición y ejecutar trayectorias con intervención humana reducida.

**Objetivo:** desarrollar un vehículo terrestre no tripulado mediante la integración de sensores de visión, LiDAR e IMU y la implementación de algoritmos de localización, mapeo y navegación autónoma, considerando rampas y pendientes del Instituto Tecnológico de Chetumal.

El proyecto plantea avanzar de automatización parcial a automatización condicional como objetivo de investigación. No se declara una certificación de nivel SAE ni una equivalencia demostrada con la conducción autónoma de vehículos de carretera.

## Arquitectura del sistema

El siguiente esquema representa la arquitectura funcional general; no sustituye el grafo real de nodos y tópicos ROS 2 ni implica que todos los enlaces hayan sido validados simultáneamente.

```mermaid
flowchart TD
    CAM[NUWA HP60C · RGB-D] --> ROS[ROS 2 Humble · Jetson Orin Nano]
    LIDAR[Unitree L2 · nube 3D e IMU] --> ROS
    ROS --> YOLO[Percepción visual · YOLO26]
    ROS --> SLAM[Localización y mapeo]
    SLAM --> NAV[Nav2 · planificación y seguimiento]
    ROS --> WEB[Interfaz web de supervisión]
    NAV --> CTRL[Control de locomoción]
    CTRL --> MOT[Motorreductores y orugas]
    MOT -. Odometría .-> ROS
```

## Hardware

| Componente | Identificación o configuración documentada |
| --- | --- |
| Computadora a bordo | NVIDIA Jetson Orin Nano Developer Kit |
| Cámara RGB-D | Yahboom NUWA HP60C |
| LiDAR | Unitree 4D LiDAR L2, con IMU |
| Locomoción | Tracción por orugas; motorreductores JGB37-3865-520, 12 V, 150 rpm reportados |
| Control de motores | Hiwonder UNO Expansion Board, comunicación I2C en pruebas de desarrollo; confirmar versión final y firmware |
| Batería | LiPo 4S, 14.8 V nominales, 6500 mAh, 96.2 Wh |
| Potencia y protección | Convertidores DC-DC, fusibles, portafusibles y paro de emergencia |
| Estructura | Chasis modular, placas de acrílico cortadas con láser CNC y carcasa impresa en 3D |

Los esquemas eléctricos definitivos, polaridades, protecciones y límites de corriente se incorporarán tras cotejarlos con el montaje final. Las tensiones nominales no son instrucciones suficientes de conexión.

## Software

| Tecnología | Función |
| --- | --- |
| Ubuntu 22.04 | Sistema operativo de desarrollo y operación reportado |
| ROS 2 Humble | Comunicación entre nodos y componentes |
| `ascamera` | Adquisición RGB-D de la NUWA HP60C |
| `unitree_lidar_ros2` | Adquisición de nube de puntos y datos inerciales |
| Python / OpenCV | Procesamiento visual y herramientas de percepción |
| Ultralytics YOLO26 | Detección de objetos, vehículos y señalamientos |
| GLIM | Línea de trabajo de SLAM durante el desarrollo |
| Nav2 | Navegación; NavFn y Regulated Pure Pursuit reportados en la etapa nacional |
| RViz2 | Visualización y diagnóstico de sensores y transformaciones |
| Arduino / Wire | Pruebas de comunicación I2C y control de motores |
| Interfaz web | Supervisión de percepción y navegación mediante Wi-Fi, reportada en la etapa nacional |

## Estado del desarrollo

| Subsistema | Estado conocido |
| --- | --- |
| Cámara NUWA HP60C | Publicación de RGB y datos de profundidad comprobada en el entorno de desarrollo |
| Unitree L2 | Nube de puntos observada a aproximadamente 11.95 Hz; se registraron incidencias de publicación intermitente |
| IMU | Tópico identificado; disponibilidad y estabilidad requieren verificación |
| Calibración cámara–LiDAR | Transformación estática provisional publicada; falta confirmar extrínsecos finales y error de reproyección |
| YOLO26 con COCO y KITTI | Pruebas de inferencia y entrenamiento documentadas durante el desarrollo |
| YOLO26n para señalamientos | Reentrenamiento con más de 7000 imágenes reportado en la memoria nacional; faltan registros finales de evaluación en el repositorio |
| Locomoción | Pruebas de movimiento realizadas; recuperar firmware y configuración final |
| Nav2 | Integración reportada en la memoria nacional; recuperar parámetros, archivos de lanzamiento y evidencias de misión |
| Alimentación autónoma | Operación de 80 minutos reportada en la memoria nacional; incorporar protocolo y condiciones de la prueba |
| Interfaz web | Implementación reportada; recuperar código y procedimiento de ejecución |

### Evolución del prototipo

1. Pruebas iniciales de adquisición de sensores y comunicación con motores.
2. Migración del entorno de desarrollo a ROS 2 Humble sobre Ubuntu 22.04.
3. Desarrollo de percepción visual RGB y pruebas de detección con YOLO.
4. Integración del LiDAR Unitree L2, transformaciones TF y experimentación con SLAM.
5. Migración del sistema a Jetson Orin Nano y trabajo de integración de navegación y locomoción.
6. Mejoras nacionales reportadas: carcasa, estructura interna, alimentación autónoma, paro de emergencia, reentrenamiento e interfaz de supervisión.

## Organización del repositorio

Estructura objetivo. Los directorios se incorporarán a medida que se recuperen sus archivos originales; este árbol no afirma que ya estén presentes.

```text
ROOMI/
├── README.md
├── docs/             # Guías, arquitectura, bitácora y memorias técnicas
├── hardware/         # Diagramas eléctricos, BOM, diseño mecánico
├── firmware/         # Control de motores y comunicación I2C
├── ros2_ws/src/       # Paquetes propios de ROS 2
├── perception/       # Visión artificial y detección de objetos
├── calibration/      # Intrínsecos, extrínsecos y transformaciones TF
├── navigation/       # SLAM, mapas y configuraciones Nav2
├── models/           # Fichas de modelos y métricas
├── scripts/          # Instalación, lanzamiento y diagnóstico
├── tests/            # Protocolos, resultados y registros de pruebas
├── evidence/         # Evidencias autorizadas para compartir
└── CHANGELOG.md      # Historial de cambios
```

## Diagnóstico inicial

Estos comandos permiten comprobar un entorno ROS 2 Humble previamente instalado. No constituyen todavía un procedimiento completo de instalación desde cero.

```bash
source /opt/ros/humble/setup.bash
ros2 node list
ros2 topic list
ros2 topic info /unilidar/cloud
ros2 topic hz /unilidar/cloud
ros2 topic info /unilidar/imu
ros2 topic info /ascamera_hp60c/camera_publisher/rgb0/image
```

Tópicos observados durante el desarrollo:

| Tópico | Tipo |
| --- | --- |
| `/ascamera_hp60c/camera_publisher/rgb0/image` | `sensor_msgs/msg/Image` |
| `/ascamera_hp60c/camera_publisher/depth0/image_raw` | `sensor_msgs/msg/Image` |
| `/ascamera_hp60c/camera_publisher/depth0/points` | `sensor_msgs/msg/PointCloud2` |
| `/unilidar/cloud` | `sensor_msgs/msg/PointCloud2` |
| `/unilidar/imu` | `sensor_msgs/msg/Imu` |
| `/cmd_vel` | Comandos de velocidad; verificar tipo y suscriptor en el montaje final |

Los tópicos, nombres de frames y parámetros deben corroborarse con los archivos de lanzamiento definitivos. Las pruebas de movimiento deberán realizarse con una zona despejada, paro de emergencia accesible y el robot asegurado cuando corresponda.

## Autores y documentación

Equipo registrado en la memoria técnica nacional de InnovaTecNM 2026:

- Miranda Patricia Pérez Camelo
- Roode Saavedra Carrera
- Abner Ramón Vargas Moreno
- María José Torres Guerrero
- José Antonio Zambrano Santiago

**Asesor:** Isaias May Canche.

Fuentes internas de esta síntesis:


La publicación de memorias, fotografías, modelos entrenados, datasets y código de terceros queda sujeta a los permisos correspondientes. La licencia del código propio y la atribución individual de contribuciones deben acordarse con el equipo antes de hacer público el repositorio.

---

**Estado de este documento:** versión inicial de la documentación del proyecto; pendiente de cotejo con el código, configuraciones y evidencias originales del prototipo final.
