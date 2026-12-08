# **Aprendizajes y Mejoras**

#### **1# Error de montaje de particiones durante el arranque**

**Síntoma:** El sistema iniciaba aparentemente con normalidad, pero después mostraba errores relacionados con las particiones y entraba en modo de emergencia.

**Diagnóstico:** Comprobé que las particiones del sistema estuvieran disponibles y revisé las entradas correspondientes en /etc/fstab

**Causa:** Algunos puntos de montaje hacían referencia a identificadores de partición que ya no coincidían con los dispositivos disponibles.

#### **2# Arranque dependiente de una pantalla conectada**

**Síntoma:** El equipo arrancaba y quedaba accesible por red cuando se encendía con una pantalla conectada, pero no respondía a las pruebas de conectividad cuando se iniciaba sin ella.

**Diagnóstico:** Comparé ambos escenarios comprobando la conectividad desde otro equipo. La falta de respuesta al ping sugería que el sistema no estaba llegando a estar accesible por red, aunque por sí sola no permitía confirmar en qué fase fallaba el arranque.

**Causa identificada:** El equipo no completaba correctamente el arranque sin detectar una pantalla conectada.

**Solución:** Utilicé un conversor VGA-HDMI para engañar al equipo haciendole creer que había un monitor conectado. Después comprobé que el sistema arrancó y era accesible por red sin pantalla.