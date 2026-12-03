# BLOOM — Organize sua vida
## Especificação de produto e implementação (PRD)

### Objetivo
Aplicativo mobile-first em português do Brasil para centralizar tarefas, agenda, compromissos, lembretes e áreas pessoais. Priorizar iOS e Android, com interface adaptável a tablets. Este documento é uma especificação, não um aplicativo instalado.

### Identidade visual
Inspirada nas cinco referências fornecidas: cartões arredondados, calendários com dias em círculos, agenda em linha do tempo, navegação inferior escura, botão central de criação, fundos creme e degradês rosa/pêssego/lilás. Usar tipografia sem serifa (Inter ou equivalente), títulos grandes, ícones lineares e contraste acessível. Paleta: creme #FCF7EE, preto #222222, rosa #F5B5D6, amarelo #FFE08A, azul #B8DDF4, verde #C6DDA6, pêssego #FFB394, lilás #DCC5F4. Não depender apenas da cor para comunicar status.

### Navegação
- Início: resumo do dia, progresso, próximos eventos, tarefas atrasadas e atalhos.
- Agenda: mês, semana, dia e lista cronológica.
- Criar (+): tarefa, evento, lembrete, nota, hábito ou categoria.
- Tarefas: caixa de entrada, hoje, próximas, atrasadas, concluídas.
- Áreas: categorias personalizáveis com conteúdo filtrado.
- Perfil/configurações: notificações, privacidade, sincronização, tema e exportação.

### Agenda e compromissos
Criar, editar, duplicar, mover e excluir eventos. Campos: título, categoria, data, início, fim, dia inteiro, fuso horário, local, link, descrição, participantes opcionais, anexos, cor e lembretes. Permitir recorrência diária, semanal, mensal, anual e personalizada, com edição de ocorrência única ou série. Mostrar conflitos de horário sem bloquear salvamento. Exibir eventos atravessando meia-noite corretamente. Pesquisa e filtros por categoria e período. Importação/exportação ICS; integração Google Calendar e Apple Calendar mediante autorização e implementação específica.

### To-do list
Tarefas com título, descrição, categoria, prazo opcional, horário opcional, prioridade, subtarefas, checklist, etiquetas, anexos e lembretes. Marcar, desfazer, arquivar, duplicar, ordenar e reagendar. Tarefas recorrentes geram próximas ocorrências sem apagar histórico. Separar prazo de horário planejado. Progresso diário calculado sobre tarefas previstas para o dia, sem dividir por zero. Permitir tarefas sem data na caixa de entrada.

### Alarmes e avisos
Notificações locais agendadas: no horário, 5/15/30 minutos, 1/2 horas, 1/7 dias antes ou horário personalizado. Permitir vários avisos por item, adiar e marcar como concluído quando a plataforma permitir. Central de avisos com histórico, permissões e teste de notificação. Reagendar ao editar, cancelar ao excluir ou concluir, tratar fuso e horário de verão. Solicitar permissão explicitamente. Se negada, mostrar aviso dentro do app e instruções para ativar. Alarmes sonoros persistentes, notificações críticas e entrega em segundo plano dependem do sistema, permissões e modo foco; não prometer entrega garantida. Usar notificações nativas, não temporizadores de página web.

### Áreas personalizáveis
Criar, editar, reordenar, arquivar e excluir categorias; selecionar nome, cor, ícone e descrição. Ao excluir, oferecer mover itens para outra categoria ou manter sem categoria. Um item tem categoria principal e etiquetas adicionais.
- Namorado: encontros, aniversários, datas especiais, ideias de presentes, lista de lugares, planos e notas privadas.
- Festas: data, local, convite, confirmação, roupa, presentes, checklist e orçamento opcional.
- Shows: artista, local, data, abertura de vendas, link oficial, ingresso/anexo, companhia, transporte e lembretes.
- Estudos: provas, trabalhos, aulas, prazos e checklist.
- Compromissos: consultas, reuniões, documentos e horários.
- Saúde: consultas, autocuidado e lembretes pessoais, sem recomendações clínicas.
- Amigos, viagens, compras, vida pessoal, finanças pessoais e categorias livres.
Cada área apresenta próximos eventos, tarefas, notas e histórico. Nenhuma categoria é obrigatória.

### Recursos complementares
Notas com texto e checklist; hábitos com frequência, marcação diária e histórico; metas com etapas; listas de compras e desejos; aniversários com repetição anual; busca global por título, notas e etiquetas; widgets nativos opcionais; modo escuro; resumo semanal; favoritos. Compartilhamento opcional de eventos/listas mediante consentimento, sem compartilhar automaticamente notas privadas. Anexos com limites de tamanho e armazenamento definidos na implementação.

### Fluxos principais
1. Primeiro acesso: escolher tema, categorias iniciais e permissões opcionais; permitir pular.
2. Criar evento: botão + > evento > título > categoria > data/hora > avisos > salvar; atualizar agenda e início.
3. Criar tarefa: botão + > tarefa > título > prazo opcional > salvar; permitir edição posterior.
4. Criar categoria: Áreas > nova > nome/cor/ícone > salvar.
5. Receber lembrete: tocar abre item; adiar cria novo aviso; concluir cancela avisos futuros daquela ocorrência.
6. Reagendar: selecionar novo horário, verificar conflitos, confirmar e atualizar notificações.

### Modelo de dados
- User: id, locale, timezone, theme, notificationPreferences.
- Category: id, userId, name, color, icon, order, archivedAt.
- Item: id, userId, categoryId, type (task/event/reminder/note/habit), title, description, startAt, endAt, dueAt, allDay, timezone, priority, status, recurrenceRule, tags, createdAt, updatedAt, completedAt.
- Subtask: id, itemId, title, completed, order.
- Reminder: id, itemId, occurrenceId, scheduledAt, offsetMinutes, status, platformNotificationId.
- Attachment: id, itemId, storageKey, mimeType, size.
- Occurrence: id, itemId, originalStart, overrideStart, status.
- HabitLog: id, itemId, localDate, completed.
Usar identificadores únicos, datas ISO 8601, regras RRULE quando apropriado e isolamento por usuário.

### Arquitetura sugerida
React Native com Expo e TypeScript; Expo Router para navegação; SQLite para persistência offline; expo-notifications para avisos nativos; backend opcional Supabase com autenticação, políticas RLS e armazenamento privado para sincronização entre dispositivos. Verificar compatibilidade das bibliotecas e permissões nas versões alvo. Para web, oferecer versão complementar, sem equivalência garantida de alarmes. Implementar migrações, tratamento de erros, fila de sincronização e prevenção de duplicatas. Não inserir chaves secretas no cliente.

### Privacidade e acessibilidade
Dados pessoais privados por padrão. Bloqueio biométrico opcional, exportação e exclusão de conta/dados, controle de compartilhamento, transporte criptografado e armazenamento seguro de credenciais. Ocultar conteúdo sensível na tela bloqueada se solicitado. Suporte a leitor de tela, tamanho de texto, contraste, alvos de toque adequados e redução de movimento. Sem anúncios por padrão (decisão proposta).

### Estados de interface
Criar estados vazios com ação útil, carregamento, erro recuperável, offline, permissão negada, busca sem resultado, conflito de agenda e confirmação para exclusão destrutiva. Exibir datas em dd/mm/aaaa e horários de 24 horas, semana iniciando segunda-feira (configurável).

### Entrega por etapas
MVP: início, agenda, tarefas, categorias, recorrência básica, notificações locais e persistência offline. Fase 2: notas, hábitos, anexos, busca avançada e sincronização. Fase 3: calendários externos, compartilhamento, widgets e metas avançadas. Recursos futuros não devem aparecer como funcionais antes de implementados.

### Critérios de aceitação
- Criar compromisso com hora e categoria e visualizá-lo no dia correto.
- Criar tarefa sem data, concluí-la e desfazer conclusão.
- Filtrar agenda e tarefas por categoria e editar categoria sem perder itens.
- Agendar aviso com permissão concedida, editar horário e verificar cancelamento do aviso antigo em dispositivo real.
- Reabrir app e recuperar dados offline.
- Testar recorrência, mudança de fuso, eventos de dia inteiro, exclusão e conflitos.
- Validar acessibilidade, privacidade e comportamento com notificações desativadas.

### Instrução para ferramenta de desenvolvimento
Implemente o MVP com componentes reutilizáveis e dados persistentes reais. Use as referências visuais como inspiração, sem copiar marcas ou telas literalmente. Não crie botões sem comportamento: implementar ou identificar como futuro. Incluir dados demonstrativos opcionais e removíveis, testes, instruções de execução e configuração de permissões. Não afirmar que alarmes, sincronização ou integrações funcionam antes de testar em ambiente apropriado.
