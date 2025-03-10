Welcome to the recipes-aws-project wiki!

Arquitectura del proyecto
<img width="703" alt="image" src="https://github.com/user-attachments/assets/35b58118-1941-4c47-95da-3c42c62bbfc3" />
# Servicios AWS utilizados en el proyecto

Este proyecto utiliza diversos servicios de AWS para garantizar escalabilidad, seguridad y eficiencia en la implementación de una aplicación de recetas.

## Amazon S3
Almacena y distribuye los archivos estáticos del frontend React.js, proporcionando alta disponibilidad y durabilidad.

## Amazon CloudFront
Mejora el rendimiento y la seguridad con entrega global de contenido mediante una red de distribución (CDN).

## Amazon VPC
Crea una red virtual privada para alojar los recursos de manera segura y segmentada.

## Amazon EC2
Hospeda la API del proyecto, permitiendo escalabilidad y configuración flexible según la demanda.

## Application Load Balancer (ALB)
Distribuye el tráfico entre instancias EC2, mejora la disponibilidad y facilita la terminación SSL.

## Amazon DynamoDB
Base de datos NoSQL optimizada para almacenar recetas con alto rendimiento y escalabilidad automática.

Estos servicios trabajan en conjunto para ofrecer una infraestructura eficiente, segura y optimizada para la aplicación. 🚀

---

Captura de pantalla del despliegue en AWS

![image](https://github.com/user-attachments/assets/3a17ffc9-a05b-45c4-9cc1-cdd4296fe98d)

