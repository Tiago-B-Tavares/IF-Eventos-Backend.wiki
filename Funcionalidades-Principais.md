
# 📌 Funcionalidades (Backend)

O backend do IF-Eventos centraliza toda a **lógica de negócio** e **persistência de dados** do sistema. Ele expõe uma **API RESTful** que atende tanto o frontend administrativo (web) quanto o aplicativo mobile (participante).

#### 🔐 Autenticação e controle de acesso
- Registro e login de usuários (organizadores e participantes)
- Integração com autenticação de terceiros via Clerk
- Definição e verificação de permissões por `role` (ex: SUPER_ADMIN, ACTIVITIES_ADMIN)

#### 📋 Gestão de entidades
- CRUD completo para:
  - Usuários (participantes e organizadores)
  - Eventos
  - Atividades vinculadas aos eventos
  - Inscrições em atividades
  - Relacionamentos entre organizadores, eventos e atividades

#### ✅ Registro de participação
- Recebimento e validação de dados de **check-in** e **check-out** (hora, inscrição, participante, atividade)
- Armazenamento do status de validação de presença (checkInValidated / checkOutValidated)

#### 📊 Consulta e análise
- Endpoints para retornar:
  - Listas filtradas (por evento, atividade, participante)
  - Dados agregados para exibição no dashboard web (ex: número de inscrições, participantes por sexo, etc.)

#### ☁️ Upload e gerenciamento de arquivos
- Upload e gerenciamento de:
  - Imagens de eventos (banners)
  - QR Codes gerados para cada atividade
- Integração com **Cloudinary** para armazenamento externo
