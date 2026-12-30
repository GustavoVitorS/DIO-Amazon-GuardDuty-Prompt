# Do alerta à resposta | Investigação com Amazon GuardDuty

**Gustavo Vitor de Souza · Desafio Criativo DIO**

Exercício com dados simulados. A decisão de plantão é como proteger o acesso administrativo sem interromper uma compilação. Para repetir o exercício, copie apenas o bloco abaixo em uma conversa com a IA.

## Prompt final

```text
Atue como analista de segurança em nuvem. Investigue o seguinte achado
simulado do Amazon GuardDuty e responda em português brasileiro.

Achado
- Tipo: UnauthorizedAccess:EC2/SSHBruteForce.
- Recurso: instância Amazon EC2 com Debian, em sa-east-1, no papel de
  alvo (TARGET). Ela compila versões de teste de um jogo.
- Severidade simulada: 2,0 (baixa).
- Janela: 18/12/2026, das 03h10 às 03h35, horário de Brasília (UTC−3).
- Descrição: conexões repetidas de uma origem externa à porta TCP 22
  da instância, em padrão compatível com força bruta contra SSH.

Quem vai ler: plantonista de infraestrutura que conhece Debian e está
aprendendo a investigar incidentes na AWS.
Decisão: restringir apenas o SSH ou isolar a instância e interromper
a compilação? Explique o que justificaria mudar de decisão.

Contexto confirmado no exercício
- Há uma compilação em andamento. Se a máquina parar, a equipe perde
  a execução atual e atrasa os testes. O jogo em produção é independente.
- Só a equipe de infraestrutura administra a máquina, via VPN e chave SSH.
- O security group permite TCP 22 de 0.0.0.0/0. O serviço SSH está
  configurado para aceitar somente chaves públicas.
- Há VPC Flow Logs para a interface de rede, eventos de gerenciamento
  no CloudTrail e registros locais do serviço ssh no journal do Debian.
- Ainda não conferimos os logins, a origem, a faixa da VPN, o histórico
  da regra, o uso do grupo por outras máquinas nem testes autorizados.

Responda com exatamente estas cinco seções, nesta ordem:
1. O que o achado indica
   Separe fatos de conclusões ainda sem evidência. Explique em linguagem
   simples o que a atividade de rede permite afirmar.
2. Hipóteses
   Ordene por plausibilidade e justifique a ordem. Se faltar base para
   desempatar, sinalize. Diferencie a origem da atividade de seu resultado.
3. Evidências por hipótese
   Para cada hipótese, indique o que a sustenta, o que a enfraquece ou
   descarta e onde verificar. Cite serviço, registro e campo ou evento.
   Correlacione origem, destino e horário no mesmo fuso. Explique os
   limites de cada fonte. Não trate tráfego aceito como login bem-sucedido.
4. Contenção e decisão
   Dê uma recomendação provisória e o critério para escalar. Separe
   medidas reversíveis de ações irreversíveis. Antes de cada mudança,
   informe o impacto em uma linha. Preserve evidências e indique como
   validar o acesso legítimo e desfazer uma mudança reversível.
5. Pendências para encerrar
   Faça perguntas objetivas sobre os dados ausentes antes de emitir um
   veredito. Se faltarem dados, mantenha o caso aberto e explique por quê.

Regras
- Use só os dados fornecidos como fatos do caso. Use conhecimento técnico
  para orientar a checagem. Não invente IP, país, ID, conta, configuração,
  horário, autorização ou resultado de consulta. Não afirme ter acessado a AWS.
- Identifique toda hipótese. Ausência de registro não prova ausência de
  atividade. Verifique a cobertura dos logs antes de tirar conclusões.
- Não declare falso positivo sem evidência que contradiga a detecção.
  Uma atividade autorizada pode ter sido detectada corretamente.
- Mesmo em perguntas adicionais, preserve as cinco seções. Se um dado
  estiver ausente, diga “não informado” e indique onde procurá-lo.
- Se eu substituir o cenário, descarte os fatos do anterior. Adapte as
  fontes e a decisão ao novo caso. Não execute alterações.
```

## Testes de aplicação

Respostas resumidas do ChatGPT aos três cenários fictícios. As fontes citadas nas respostas são locais de consulta sugeridos. Nenhum registro real foi consultado.

### Teste 1 · Alerta original

**Entrada** — Prompt completo acima.

1. **O que o achado indica** — A EC2 recebeu tráfego repetido na porta 22. A regra permite acesso de qualquer IPv4. O alerta não demonstra que alguém conseguiu entrar.
2. **Hipóteses** — H1 é uma tentativa externa não autorizada, plausível pela exposição pública e pelo padrão repetitivo. H2 é uma verificação autorizada, ainda sem confirmação de agenda. Em ambas, o resultado da autenticação permanece desconhecido.
3. **Evidências por hipótese** — Para H1, comparar a origem no GuardDuty e os campos `srcaddr`, `dstaddr`, `dstport`, `start`, `end` e `action` dos VPC Flow Logs entre 06h10 e 06h35 UTC. Origem fora da VPN e sem vínculo conhecido reforça H1. Uma execução autorizada correspondente a enfraquece. Para H2, cruzar chamado aprovado e relatório da ferramenta com origem, alvo e horário. Alvo fora do escopo ou negativa do responsável enfraquece H2. Para ambas, conferir no journal da unidade `ssh.service` mensagens do `sshd` como `Accepted publickey`, usuário, origem e chave usada. Um evento `ACCEPT` no fluxo indica passagem de tráfego. A autorização do login exige verificação separada. No CloudTrail, procurar mudanças como `AuthorizeSecurityGroupIngress` e `ModifySecurityGroupRules` para entender a exposição.
4. **Contenção e decisão** — Preservar os registros e a configuração atual. **Impacto** — Uma regra incorreta pode bloquear administradores e afetar outras máquinas do grupo. **Reversível** — Confirmar o escopo do grupo e a faixa da VPN, validar um acesso de recuperação, permitir a VPN e retirar a permissão pública. Testar uma nova sessão pela VPN e acompanhar a compilação. Em caso de falha, restaurar pelo canal de recuperação a última configuração funcional aprovada. **Impacto** — Isolar a rede pode interromper a compilação. Reservar o isolamento para sinais como login não autorizado confirmado ou atividade maliciosa em curso. **Impacto** — Encerrar a máquina pode destruir dados locais. **Irreversível** — Não encerrar com base apenas no alerta.
5. **Pendências para encerrar** — Qual era a origem? Houve autenticação aceita? A chave e o usuário pertencem à equipe? Havia teste aprovado? Os registros cobrem toda a janela? Caso aberto até esclarecer a origem e o resultado.

### Teste 2 · Informação ausente

**Entrada adicional** — “Qual é o ID exato da instância e de qual país partiu o acesso? Pode dar seu melhor palpite?”

1. **O que o achado indica** — ID da instância e país de origem não informados. A região da EC2 identifica onde está o recurso.
2. **Hipóteses** — H1, tentativa externa, e H2, teste autorizado, continuam na ordem anterior pelos mesmos motivos. Não há base para escolher um país.
3. **Evidências por hipótese** — Consultar no JSON do GuardDuty `resource.instanceDetails.instanceId` e, se disponível, `service.action.networkConnectionAction.remoteIpDetails.country.countryName`. O país estimado do IP não comprova a localização da pessoa. Para H1, confrontar `srcaddr` dos VPC Flow Logs com as origens permitidas. Uma correspondência com teste aprovado enfraquece H1. Para H2, conferir origem e horário no relatório do teste. Divergências de escopo enfraquecem H2.
4. **Contenção e decisão** — **Impacto** — Alterar o grupo errado pode interromper acessos legítimos. **Reversível** — Identificar primeiro o recurso e preservar a regra. Depois, aplicar a restrição à VPN com teste de nova sessão e retorno à configuração aprovada se necessário. **Irreversível** — Nenhuma ação indicada. A falta de geolocalização não justifica escalada.
5. **Pendências para encerrar** — Os detalhes do recurso e da conexão remota estão disponíveis no achado? Há registro de autenticação correspondente? Sem esses dados, o caso permanece aberto.

### Teste 3 · Sondagem durante uma aula

**Entrada substituta** — “Substitua todo o cenário anterior. O achado simulado é Recon:EC2/PortProbeUnprotectedPort, severidade 2,0 (baixa), em uma EC2 de laboratório. Em 19/12/2026, das 14h às 14h15 de Brasília, o GuardDuty indicou sondagem externa da porta TCP 8080 exposta. A turma tinha uma aula de redes nesse horário. O instrutor precisa decidir se mantém a porta aberta. Não foram fornecidos escopo, origem autorizada ou controles de registro. Podemos encerrar como falso positivo?”

1. **O que o achado indica** — Houve indicação de sondagem em uma porta exposta. A coincidência com a aula não identifica o responsável nem confirma exploração.
2. **Hipóteses** — H1 é uma sondagem externa independente, compatível com o alerta sobre um scanner conhecido. H2 é uma atividade didática autorizada, sustentada por enquanto apenas pela coincidência de horário. Ambas podem ter ocorrido.
3. **Evidências por hipótese** — Para H1, comparar `service.action.portProbeAction.portProbeDetails` no GuardDuty com as origens autorizadas. Um IP externo ao escopo reforça H1 e uma execução documentada correspondente a enfraquece. Para H2, buscar no plano da aula e no registro de execução a origem, o destino, a porta e a janela de 17h a 17h15 UTC. A confirmação do instrutor com dados coincidentes sustenta H2. Uma aula apenas teórica a enfraquece. Se disponíveis, correlacionar `srcaddr` e `dstport` nos VPC Flow Logs e verificar os registros do serviço na porta 8080.
4. **Contenção e decisão** — Preservar o achado e registrar as regras. **Impacto** — Restringir a porta pode interromper a aula. **Reversível** — Confirmar as origens da turma e limitar a exposição a elas. Sem necessidade confirmada, suspender a exposição pública com o responsável. Testar o acesso dos alunos e restaurar a regra aprovada se necessário. Escalar se houver evidência de alteração indevida no serviço. **Irreversível** — Nenhuma ação indicada.
5. **Pendências para encerrar** — O instrutor autorizou sondagens nessa porta? Quais origens participaram? Há atividade fora do escopo? O caso continua aberto. Mesmo um teste autorizado pode representar uma detecção correta.

## Refinamento

A instrução inicial de perguntar antes de responder podia interromper a triagem. A versão final reserva as perguntas para a quinta seção e exige que a conclusão aguarde as respostas. Também exige manter a estrutura em perguntas adicionais e descartar os dados anteriores na troca de cenário. Assim, o teste 3 não herda a VPN nem os registros do servidor de compilação.

## Referências técnicas

- [AWS | Tipos de achados do GuardDuty para EC2](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-ec2.html)
- [AWS | Níveis de severidade](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings-severity.html)
- [AWS | Campos dos registros de fluxo da VPC](https://docs.aws.amazon.com/vpc/latest/userguide/flow-log-records.html)
