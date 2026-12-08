# Laboratorio N.º 2 de Robótica — UR3e

Simulación y programación del robot colaborativo **Universal Robots UR3e**, utilizando **URSim (PolyScope), ROS 2 Jazzy y RViz**.

## 1. Objetivo

Implementar y comprobar movimientos articulares y cartesianos de un manipulador UR3e en un entorno completamente virtual, verificando su ejecución mediante la integración entre URSim y ROS 2.

Se desarrollaron rutinas con instrucciones `MoveJ` y `MoveL`, una secuencia híbrida de operación simulada y pruebas de velocidad de ejecución.

## 2. Programas desarrollados

### UR3e_MoveJ_4Posiciones.urp

Rutina de movimientos articulares que parte desde Home y recorre cuatro posiciones de trabajo mediante `MoveJ`.

### UR3e_MoveJ_MoveL.urp

Extensión de la rutina anterior que incorpora un movimiento lineal `MoveL` de 30 mm en el eje Z de la base, manteniendo la orientación del TCP.

Parámetros del movimiento lineal:

- Velocidad: 50 mm/s.
- Aceleración: 200 mm/s².

### UR3e_Rutina_Hibrida.urp

Rutina que combina movimientos articulares y cartesianos para representar una operación de inspección:

1. Recorrido hacia la zona de trabajo mediante `MoveJ`.
2. Aproximación vertical de 30 mm mediante `MoveL`.
3. Pausa de 2 segundos para simular una inspección.
4. Retirada vertical de 30 mm mediante `MoveL`.
5. Retorno a Home mediante `MoveJ`.

La ejecución se verificó en URSim y RViz.

## 3. Inicialización del entorno

Los siguientes pasos corresponden a un equipo con ROS 2 Jazzy, Docker y Universal Robots ROS 2 Driver previamente instalados.

### Terminal 1 — Iniciar Docker y URSim

```bash
sudo service docker start
sudo docker start ursim
sudo docker ps
```

Estos comandos reutilizan el contenedor Docker existente llamado `ursim`.

Si todavía no se ha creado el simulador, puede iniciarse con:

```bash
source /opt/ros/jazzy/setup.bash
ros2 run ur_client_library start_ursim.sh -m ur3e
```

### Acceder a PolyScope

Abrir en el navegador:

http://127.0.0.1:6080/vnc.html

Comprobar que el robot virtual esté encendido, con los frenos liberados y en estado `Normal`.

### Terminal 2 — Iniciar ROS 2 y RViz

```bash
source /opt/ros/jazzy/setup.bash
unset CYCLONEDDS_URI
ros2 launch ur_robot_driver ur_control.launch.py ur_type:=ur3e robot_ip:=192.168.56.101 launch_rviz:=true
```

La dirección `192.168.56.101` corresponde a la configuración del URSim utilizada durante las pruebas.

Mantener abiertas las terminales y la interfaz de PolyScope durante la ejecución.

## 4. Ejecución de los programas

Desde PolyScope:

1. Abrir uno de los archivos `.urp`.
2. Verificar que el robot esté en estado `Normal`.
3. Desactivar `Program Loops Forever` para una ejecución única.
4. Seleccionar la velocidad global deseada.
5. Ejecutar el programa mediante `Play`.
6. Observar el movimiento simultáneamente en PolyScope y RViz.

## 5. Resultados experimentales

Se midió el tiempo total de ejecución de la rutina híbrida para diferentes porcentajes de velocidad global, manteniendo los mismos puntos de destino y la pausa programada de dos segundos.

| Velocidad global | Tiempo total |
|---|---:|
| 25 % | 36,00 s |
| 50 % | 18,00 s |
| 100 % — prueba 1 | 10,90 s |
| 100 % — prueba 2 | 10,48 s |
| 100 % — promedio | 10,69 s |

Los tiempos se registraron utilizando un cronómetro manual.

Se observó una reducción aproximada del **70,3 %** en el tiempo total al aumentar la velocidad global del 25 % al 100 %. La relación no es perfectamente proporcional debido a la pausa programada y a las condiciones de aceleración y desaceleración.

## 6. Observaciones

- Los movimientos realizados desde PolyScope se reflejaron en RViz mediante el controlador de ROS 2.
- `MoveJ` permite alcanzar posiciones mediante movimientos articulares sin imponer una trayectoria recta del TCP.
- `MoveL` permite ejecutar desplazamientos cartesianos rectilíneos.
- La rutina híbrida completó las etapas de aproximación, operación simulada, retirada y retorno a Home.
- Las mediciones de tiempo son aproximadas y no constituyen una evaluación de precisión del robot.

## 7. Archivos del repositorio

- `UR3e_MoveJ_4Posiciones.urp`
- `UR3e_MoveJ_MoveL.urp`
- `UR3e_Rutina_Hibrida.urp`
- `README.md`

Los archivos `.urp` pueden abrirse desde PolyScope en un entorno URSim compatible.

**Nota:** El repositorio contiene los programas y su documentación. No incluye Docker, ROS 2 ni el entorno completo de simulación.
