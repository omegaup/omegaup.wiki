# Prerrequisitos
* Instalar la máquina virtual como se describe en "([Como empezar a desarrollar] (https://github.com/omegaup/omegaup/wiki/C%C3%B3mo-empezar-a-desarrollar))"
* Supongamos que la máquina virtual quedó instalada en `c:\documentos\omegaup\vm`

# Software
* Descarga e instala WinSCP ([disponible aquí](https://winscp.net/eng/download.php))
* Descarga Puttygen ([disponible aquí](https://winscp.net/eng/downloads.php#putty))
* Descarga e instala Xming ([disponible aquí](http://www.straightrunning.com/XmingNotes/#head-121))

# Llave SSH
Vagrant utiliza una llave SSH para acceder a la máquina virtual en formato OpenSSH, necesitamos convertirla a formato Putty para poder utilizarla con WinSCP.
* Abre puttygen
* Busca la llave que generó Vagrant durante la intalación. Debería estar en una ruta parecida a:
`C:\documentos\omegaup\vm\.vagrant\machines\default\virtualbox\private_key`
* Guarda la llave privada, digamos en el mismo directorio, pero en formato putty:
`C:\documentos\omegaup\vm\.vagrant\machines\default\virtualbox\private_key.ppk`

# Configuración de WinSCP
* Nueva sesión
* Puerto, usuario
* Llave SSH
* Guardar
* Configurar editor

# Configuracion de Putty para usar Xming
* Definir