Requisitos do Ambiente de Desenvolvimento
Guia rápido para configurar a máquina de desenvolvimento e compilar o CantinaFast.
1. JDK 21 (LTS)
Necessário para compilar o código Java 21 e utilizar o utilitário jpackage.
Instalação via Terminal (PowerShell como Administrador): winget install EclipseAdoptium.Temurin.21.JDK
Download manual: [https://adoptium.net/](https://www.google.com/url?sa=E&q=https%3A%2F%2Fadoptium.net%2F)
2. Inno Setup 6
Necessário para a geração do instalador executável (.exe) para Windows.
Instalação via Terminal (PowerShell como Administrador): winget install JRSoftware.InnoSetup
Download manual: [https://jrsoftware.org/isdl.php](https://www.google.com/url?sa=E&q=https%3A%2F%2Fjrsoftware.org%2Fisdl.php)
3. Maven Wrapper
Não requer instalação externa. O projeto já inclui o Maven Wrapper configurado na raiz:
No Windows, utilize o comando mvnw.cmd.
No Linux/macOS, utilize ./mvnw.
4. Configuração das Variáveis de Ambiente (Windows)
Certifique-se de que as ferramentas estão acessíveis no sistema adicionando os caminhos abaixo à variável de ambiente Path:
C:\Program Files\Eclipse Adoptium\jdk-21.x.x\bin (ou a pasta bin onde o seu JDK 21 foi instalado, configurando também a variável JAVA_HOME).
C:\Program Files (x86)\Inno Setup 6 (pasta onde se localiza o executável do Inno Setup).