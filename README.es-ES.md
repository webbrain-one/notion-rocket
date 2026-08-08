

# notion-rocket 🚀🚀
Una herramienta CLI para sincronizar tus notas de RocketBook con Notion.

## API de Google Drive
Antes de usar la CLI, asegúrate de crear un proyecto en Google Cloud Platform con la API de Google Drive habilitada:

1. Para crear un proyecto y habilitar una API, consulta [Crear un proyecto y habilitar la API](https://developers.google.com/workspace/guides/create-project). 
**Nota**: Si ya tienes una cuenta de Google, es muy probable que también tengas una cuenta de Google Cloud Platform, pero, si no es así, también puedes [crear una nueva cuenta de Google](https://support.google.com/accounts/answer/27441?hl=en).

2. Crea credenciales de autorización para la aplicación; para aprender a crear credenciales para una aplicación de escritorio, consulta [Crear credenciales](https://developers.google.com/workspace/guides/create-credentials). Asegúrate de descargar el JSON del cliente OAuth creado, ya que lo necesitarás para ejecutar la aplicación.

3. Una vez que se hayan configurado el proyecto y las credenciales, deberás habilitar la API de Google Drive. Para habilitar la API de Google Drive, puedes hacerlo desde el [Portal de administración de APIs y servicios](https://console.cloud.google.com/apis/api/drive.googleapis.com/overview)
