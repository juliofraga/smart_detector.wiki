# 🗄 Banco de Dados

O **Smart Detector** utiliza **MySQL/MariaDB** para armazenar:

- Usuários (com senha criptografada e perfil de acesso)  
- Histórico de eventos (com filtros e paginação)  
- Classificações de risco, tipos de ameaça, atributos de eventos e LLM's
- Configurações do sistema

📌 Abaixo vemos o modelo Entidade-Relacionamento do sistema.

<img width="862" height="811" alt="image" src="https://github.com/user-attachments/assets/a2147ffd-45ed-48cd-9c3b-44b157a90fa1" />


O modelo também está disponível no [Documento de Visão](https://docs.google.com/document/d/1P7r6BGtwZaRl5AAXQsSczsxB3UWC3Qzr/edit?usp=drive_link&ouid=108593861321601844373&rtpof=true&sd=true)