**Nota:** Se recomienda descargar las imagenes para mejor legibilidad.

***

# Diagrama de Clases
Debido a la cantidad de entidades se hicieron 3 diagramas adicionales, uno de cada paquete, para profundizar con mayor facilidad en cada uno
## Diagrama Completo
![Diagrama de clases con los 3 paquetes](https://raw.githubusercontent.com/puj-course/FIS_2610_3513_G5/main/docs/diagramas/Diagrama%20de%20clases/Diagrama%20de%20Clases%20Completo.jpg)
## Diagrama Paquete Dominio
![Dominio](https://raw.githubusercontent.com/puj-course/FIS_2610_3513_G5/main/docs/diagramas/Diagrama%20de%20clases/Diagrama%20Paquete%20Dominio.png)
## Diagrama Paquete Patrones GoF
![Patrones GoF](https://raw.githubusercontent.com/puj-course/FIS_2610_3513_G5/main/docs/diagramas/Diagrama%20de%20clases/Diagrama%20Paquete%20PatronesGoF.png)
## Diagrama Paquete Service
![Service](https://raw.githubusercontent.com/puj-course/FIS_2610_3513_G5/main/docs/diagramas/Diagrama%20de%20clases/Diagrama%20Paquete%20Service.png)

***

# Diagrama de Bases de Datos
![E-R BD](https://raw.githubusercontent.com/puj-course/FIS_2610_3513_G5/main/docs/diagramas/Diagrama%20E-R%20de%20Base%20de%20Datos.png)

***

# Diagrama de Componentes
![Componentes](https://raw.githubusercontent.com/puj-course/FIS_2610_3513_G5/main/docs/diagramas/Diagrama%20de%20Componentes.png)

***

# Diagrama de Despliegue
## Diagrama de Despliegue Pre-Deployment
![Despliegue](https://raw.githubusercontent.com/puj-course/FIS_2610_3513_G5/main/docs/diagramas/Diagrama%20de%20Despliegue%20Pre-Deployment.png)

## Diagrama de Despliegue Post-Deployment
![Despliegue](https://raw.githubusercontent.com/puj-course/FIS_2610_3513_G5/main/docs/diagramas/Diagrama%20de%20Despliegue%20Post-Deployment.png)

**Cambios esperados al desplegar la aplicación:**
* El navegador pasa a ser un nodo separado, ya que representa el dispositivo del usuario final
* El Front-End se despliega en un servidor web dedicado como Netlify o Vercel
* El Back-End corre en un servidor de aplicaciones como Railway o Render
* H2 se reemplaza por PostgreSQL en un servidor de base de datos separado, ya que H2 en memoria no es apta para producción porque los datos se pierden al reiniciar
* HTTP pasa a HTTPS en todas las comunicaciones para seguridad