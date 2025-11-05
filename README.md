# UNALSI

# ¿Qué es AWS Lambda?

**AWS Lambda** es un servicio de computación sin servidor (*serverless*) ofrecido por **Amazon Web Services (AWS)**.  
Permite ejecutar código en respuesta a eventos sin necesidad de aprovisionar o administrar servidores.

- **Modelo serverless:** El desarrollador se enfoca solo en el código; AWS gestiona la infraestructura.  
- **Eventos disparadores:** Lambda se activa por eventos como cambios en **S3**, actualizaciones en **DynamoDB**, llamadas **HTTP** vía **API Gateway**, entre otros.

---

## Características destacadas

- **Escalabilidad automática:** Lambda escala automáticamente según la cantidad de eventos recibidos.  
- **Facturación por uso:** Solo se paga por el tiempo de ejecución del código (en milisegundos).  
- **Lenguajes soportados:** Node.js, Python, Java, Go, Ruby, entre otros.  
- **Integración con otros servicios AWS:** Se conecta fácilmente con S3, DynamoDB, CloudWatch, etc.

---

## Casos de uso mencionados

- Procesamiento de imágenes o archivos subidos a **S3**.  
- Automatización de tareas administrativas.  
- Backend para aplicaciones web o móviles.  
- Validación de datos en tiempo real.

---

## Ejemplo práctico del video

Es un ejemplo básico de despliegue de una función Lambda:

1. Se configura una función que responde a un evento.  
2. Se define el código directamente en la consola de AWS.  
3. Se prueba la función con un evento simulado.  
4. Se observa la ejecución y el resultado en tiempo real.

