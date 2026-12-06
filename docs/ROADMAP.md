# Roadmap e critérios de prontidão

O roadmap é orientativo. As etapas só devem ser marcadas como concluídas após evidência verificável.

## Etapa 1: diagnóstico e fundação

- [ ] Inventariar a aplicação existente e suas integrações.
- [ ] Mapear fluxos, tabelas, funções e dependências.
- [ ] Registrar arquitetura atual e riscos conhecidos.
- [ ] Definir ambientes de desenvolvimento, teste e produção.
- [ ] Configurar versionamento e processo de revisão.

## Etapa 2: segurança e isolamento

- [ ] Validar autenticação e recuperação de conta.
- [ ] Validar autorização no servidor e nas APIs.
- [ ] Testar isolamento entre organizações (multi-tenant).
- [ ] Revisar políticas de acesso ao banco de dados.
- [ ] Revisar upload, download e permissões de arquivos.
- [ ] Proteger segredos e variáveis de ambiente.
- [ ] Configurar logs, monitoramento e alertas.
- [ ] Testar backup e recuperação.
- [ ] Executar testes de segurança e corrigir achados.

## Etapa 3: produto e qualidade

- [ ] Validar cadastro e gestão de equipamentos.
- [ ] Validar ciclo completo dos chamados.
- [ ] Validar permissões por organização, unidade e função.
- [ ] Validar manutenção preventiva e calibração.
- [ ] Validar notificações e agenda.
- [ ] Validar comportamento da MIA com fontes autorizadas.
- [ ] Executar testes de regressão e acessibilidade.

## Etapa 4: privacidade e conformidade

- [ ] Mapear dados pessoais e finalidades de tratamento.
- [ ] Revisar política de privacidade e termos aplicáveis.
- [ ] Implementar gestão de consentimento quando necessária.
- [ ] Configurar analytics com minimização de dados.
- [ ] Impedir envio de dados de pacientes, exames ou conteúdo confidencial a ferramentas de analytics.
- [ ] Definir retenção, exclusão e atendimento aos direitos dos titulares.

## Etapa 5: piloto controlado

- [ ] Definir organização piloto e escopo.
- [ ] Preparar dados fictícios ou devidamente autorizados.
- [ ] Validar onboarding e treinamento.
- [ ] Medir estabilidade, usabilidade e tempo de atendimento.
- [ ] Registrar feedback e priorizar correções.
- [ ] Aprovar formalmente a expansão após avaliação do piloto.

## Regra de mudança

Preservar o projeto existente. Não reconstruir, remover módulos, executar migrações destrutivas ou alterar dados de produção sem auditoria, plano de reversão e autorização específica.
