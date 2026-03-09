# secure-ssh-2fa-ubuntu
**Secure SSH with 2FA (PAM + Google Authenticator) – Ubuntu Server**

## 📌 Descripción:
Configuración de acceso seguro por SSH en Ubuntu Server usando autenticación en dos factores (2FA) con PAM y TOTP (Google Authenticator).  
El objetivo era fortalecer el acceso remoto añadiendo una segunda capa de seguridad además de la contraseña.

SSH da acceso completo al sistema. En entornos reales se protege con:
  - contraseña fuerte o claves SSH
  - autenticación en dos factores (2FA) 
  - restricciones de acceso

Este proyecto simula un escenario real de hardening básico en Linux.

## 🔑 Arquitectura:

El entorno consiste en un cliente (portátil) que se conecta por SSH a una máquina Ubuntu Server virtualizada en VirtualBox dentro de la misma red local.
El acceso está protegido mediante autenticación en dos factores usando PAM y Google Authenticator (TOTP).

## ⚙️ Tecnologías usadas:

- Ubuntu Server (VirtualBox)  
- OpenSSH  
- PAM (Pluggable Authentication Modules)  
- Google Authenticator (TOTP)  
- VirtualBox

## 🛠️ Implementación:

1. Instalación de paquetes
Instalación de openssh-server y libpam-google-authenticator

2. Configuración de TOTP
Generación del secreto con google-authenticator y vinculación con la app

3. Configuración de PAM (sshd)
Modificación de /etc/pam.d/sshd para añadir pam_google_authenticator.so

4. Configuración de SSH (sshd_config)
Ajuste de los parámetros necesarios para permitir autenticación con contraseña y segundo factor

5. Reinicio del servicio SSH
Aplicación de cambios con sudo systemctl restart ssh
![Estado del servicio SSH](images/ssh-status.png)

7. Comprobación del acceso con 2FA  
Se realizó una prueba de conexión por SSH desde otra terminal para verificar el funcionamiento del doble factor.

``bash
ssh usuario@ip-del-servidor

![Conexión SSH con 2FA](images/ssh-login.png)

## 🎯 Resultado esperado:
1. petición de contraseña
2. petición de código TOTP desde Google Authenticator

## ⚠️ Problemas encontrados:
- Diferencias entre NAT y adaptador puente en VirtualBox durante la prueba de conexión por SSH desde otra terminal.


