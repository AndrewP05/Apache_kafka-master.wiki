
![image](https://github.com/user-attachments/assets/ea44829c-c476-4aa4-9d4c-f674cfdc0db4)


# Introducción al Aplicativo y su Funcionamiento

Este aplicativo está basado en Apache Kafka para gestionar la mensajería entre productores y consumidores, permitiendo la interacción a través de una interfaz gráfica desarrollada en Java. El diseño modular del proyecto facilita la separación de responsabilidades, la escalabilidad, y la tolerancia a fallos, aspectos cruciales para aplicaciones de mensajería distribuidas.

## Propósito del Aplicativo

- **Producción de Mensajes:**  
  Los productores envían mensajes a tópicos específicos de Kafka.

- **Consumo de Mensajes:**  
  Los consumidores se suscriben a uno o varios tópicos y reciben los mensajes publicados.  
  Es posible configurar los consumidores para que reciban todos los mensajes de un tópico (modelo *publish/subscribe*) asignándoles `group.id` únicos.

- **Administración de Tópicos:**  
  El sistema permite crear y gestionar tópicos (configurando particiones y factores de replicación) y actualizar dinámicamente la lista de tópicos disponibles mediante la API de *AdminClient*.

## Estructura del Proyecto

La organización del proyecto se basa en una estructura de paquetes que separa la lógica de negocio, la administración y la interfaz de usuario. Una estructura típica es la siguiente:

- **`com.apache.kafka.producer`:**  
  Contiene la lógica para la producción de mensajes, incluyendo la configuración del `KafkaProducer` y métodos para el envío de mensajes a los tópicos.

- **`com.apache.kafka.consumer`:**  
  Incluye la lógica para consumir mensajes, la configuración del `KafkaConsumer`, la suscripción a tópicos, y la gestión de hilos para la actualización en tiempo real.

- **`com.apache.kafka.admin`:**  
  Agrupa las clases y métodos relacionados con la administración del clúster de Kafka. Aquí se implementan funciones como la creación de tópicos y la consulta de la lista de tópicos existentes utilizando el `AdminClient`.

- **`com.apache.kafka.ui`:**  
  Contiene las interfaces gráficas (desarrolladas con Swing) para:
  - Enviar mensajes (Productor).
  - Consumir mensajes (Consumidor).
  - Administrar la creación y actualización de tópicos.

Esta estructura permite una clara separación de responsabilidades, lo que facilita tanto el mantenimiento como la extensión del aplicativo.

## Funcionamiento del Proyecto

El flujo de funcionamiento del aplicativo se puede resumir en los siguientes pasos:

1. **Configuración Inicial:**
   - Se establecen las configuraciones de Kafka (por ejemplo, `bootstrap.servers`, serializers, etc.) que serán utilizadas por el productor, consumidor y las operaciones de administración.
   
2. **Producción de Mensajes:**
   - **Interfaz del Productor:**  
     El usuario ingresa el mensaje y selecciona el tópico de destino desde un listado dinámico (cargado a través de la API de administración).
   - **Envío de Mensaje:**  
     El mensaje se envía mediante el `KafkaProducer` al tópico seleccionado. Se puede gestionar la confirmación de recepción mediante el objeto `RecordMetadata`.

3. **Consumo de Mensajes:**
   - **Interfaz del Consumidor:**  
     El usuario selecciona el tópico del cual desea recibir mensajes. Se puede configurar cada consumidor con un `group.id` único para el modelo de *broadcast*, o con un `group.id` común para repartir la carga de trabajo.
   - **Recepción y Visualización:**  
     Un hilo dedicado realiza consultas periódicas (polling) al tópico, y los mensajes se muestran en tiempo real en la interfaz gráfica actualizando un área de texto. Se utiliza el Event Dispatch Thread (EDT) de Swing para mantener la interfaz responsiva.

4. **Administración de Tópicos:**
   - **Interfaz de Creación de Tópicos:**  
     Permite al usuario crear nuevos tópicos especificando el nombre, número de particiones y factor de replicación. Esta operación se realiza mediante la API de `AdminClient`.
   - **Refresco de Tópicos:**  
     Tanto en las interfaces de productor como de consumidor se incluye una funcionalidad para actualizar la lista de tópicos (por ejemplo, mediante un botón de “Refrescar”), lo que permite integrar nuevos tópicos sin reiniciar la aplicación.

## Conclusión

El aplicativo ofrece una solución integral para la mensajería distribuida, combinando:

- **Interacción Sencilla:**  
  A través de interfaces gráficas intuitivas para la producción, consumo y administración de mensajes.

- **Flexibilidad Dinámica:**  
  Mediante la selección y actualización en tiempo real de los tópicos disponibles, permitiendo crear nuevos tópicos y adaptar la configuración de forma dinámica.

- **Escalabilidad y Resiliencia:**  
  Gracias a la arquitectura de Apache Kafka, que gestiona la división de cargas en particiones y la replicación de datos, asegurando la tolerancia a fallos y un procesamiento paralelo eficiente.

Esta arquitectura modular es adecuada tanto para ambientes de desarrollo y pruebas como para despliegues en producción, y facilita la creación de aplicaciones que requieren procesamiento paralelo, alta disponibilidad y una administración dinámica de los flujos de datos.


