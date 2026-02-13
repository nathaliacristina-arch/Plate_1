# Controle de Acesso Veicular - PlateDetect

## Arquitetura e Banco de Dados
- [x] Definir schema de banco de dados (veículos, logs de acesso, usuários)
- [x] Configurar migrações do Drizzle
- [x] Implementar query helpers no server/db.ts

## Autenticação e Controle de Acesso
- [x] Estender schema de usuários com campo de role (porteiro/gestor)
- [x] Implementar adminProcedure para gestores
- [x] Implementar protectedProcedure para porteiros
- [x] Criar página de login/redirecionamento por papel

## Detecção de Placas (YOLOv8)
- [x] Instalar dependências de YOLOv8 (ultralytics, opencv)
- [x] Criar endpoint de upload de imagem/frame
- [x] Implementar função de detecção de placas
- [x] Implementar função de OCR para leitura de placas
- [x] Criar endpoint de processamento em tempo real

## Interface do Porteiro
- [x] Criar página de monitoramento em tempo real
- [x] Implementar visualização de câmera/upload de frame
- [x] Implementar display de placa detectada
- [x] Implementar botão de liberar/negar acesso
- [x] Implementar matching automático com veículos cadastrados
- [x] Implementar histórico de ações do porteiro

## Gestão de Veículos
- [x] Criar página de cadastro de veículos
- [x] Implementar formulário com campos: colaborador, departamento, placa, modelo, cor, status
- [x] Criar página de listagem de veículos
- [x] Implementar edição de veículos
- [x] Implementar exclusão de veículos
- [x] Implementar busca e filtros

## Dashboard de Logs
- [x] Criar página de dashboard com histórico de acessos
- [x] Implementar tabela com: timestamp, placa, colaborador, departamento, ação
- [x] Implementar filtros: data, placa, departamento, colaborador
- [x] Implementar busca por placa
- [x] Implementar exportação de dados (CSV)

## Testes e Validações
- [x] Escrever testes unitários para procedures
- [x] Testar fluxo de autenticação
- [ ] Testar detecção de placas
- [ ] Testar matching de veículos
- [ ] Testar filtros do dashboard

## Melhorias - Captura em Tempo Real
- [x] Implementar captura de webcam em tempo real
- [x] Configurar intervalo de 2 segundos para detecção
- [x] Adicionar data e horário ao dashboard
- [x] Implementar sistema de áudio (sucesso/falha)
- [x] Armazenar apenas imagens com placas detectadas

## Deploy e Entrega
- [ ] Revisar segurança e permissões
- [ ] Testar fluxo completo
- [ ] Criar checkpoint final
- [ ] Documentar uso do sistema
