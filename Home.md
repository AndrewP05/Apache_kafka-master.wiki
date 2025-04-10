# Aplicativo para creación de tópicos y envió de mensajes.
Aplicativo que permite enviar mensajes en un topic usando Apache Kafka, un consumidor y un proveedor.
## Herramientas 
| Requerimientos | Versión |
| ------------- | ------------- |
| JDK | 17 o superior |
| Apache Kafka | 4.0.0 o superior |

# **Sistemas Distribuidos**  

## **Integrantes**   
- **Andres Santiago Puentes Munevar**  

### **Profesor:**  
**Giovanny Alexander Briceño Riveros**  

📍 **Bogotá, 2025**  

---  

## **Instrucciones para Descargar y Ejecutar el Programa en Visual Studio Code IDE 1.97.2**  

### **1️⃣ Descargar Visual Studio Code IDE 1.97.2**  
Si aún no tienes Visual Studio Code instalado, sigue estos pasos:  
1. Descarga  Visual Studio Code 1.97.2 desde la página oficial:  
   - [https://code.visualstudio.com/Download](https://code.visualstudio.com/Download)  
2. Instala Visual Studio Code siguiendo las instrucciones según tu sistema operativo.  
3. Asegúrate de tener configurado **Python 3.x o superior**.  

### **2️⃣ Clonar el Repositorio**  
1. Abre la terminal o Git Bash y ejecuta:  
   ```bash
   git clone [URL_DEL_REPOSITORIO]
   ```
2. Abre Visual Studio Code y selecciona **"Abrir Archivo"**.  
3. Navega hasta la carpeta donde clonaste el repositorio y ábrelo.  

### **3️⃣ Ejecutar la Aplicación**  
1. Descargar [Apache Kafka 4.0.0](https://kafka.apache.org/downloads)
2. Mover la carpeta Kafka a la raiz `C:` y le dejamos solo el nombre `Kafka`
3. Entramos a la carpeta y creamos la carpeta `kafka-logs`
4. Vamos a la carpeta config y buscamos el archivo `SERVER.PROPERTIES` donde abriremos el archivo con el bloc de notas
5. Buscamos la seccion Log Basic en el archivo y colocamos `log.dirs=/kafka/kafka-logs`
6. Volvemos a la carpeta kafka y abrimos el `cmd`
7. Ponemos el comando `cd bin` y luego `cd windows`
8. Colocamos el comando `".\kafka-storage.bat" format --standalone -t $KAFKA_CLUSTER_ID -c "C:\kafka\config\server.properties"`
9. Luego de la ejecución del comando, ponemos dos veces el comando `cd ..`
10. Ejecutamos el comando `.\bin\windows\kafka-server-start.bat .\config\server.properties` para ejecutar el servidor
11. Ejecutamos en el aplicativo **TopicCreationUI**
12. Ejecutamos en el aplicativo **ProducerUI**
13. Ejecutamos en el aplicativo **ConsumerUI**
