🚀 SIEM Híbrido: Raspberry Pi 2 + Grafana Cloud + CachyOS

Este projeto demonstra a implementação de um sistema de Gerenciamento de Eventos e Informações de Segurança (SIEM), integrando hardware local legado com inteligência em nuvem. O objetivo principal foi consolidar conhecimentos práticos em Cybersecurity, monitoramento de rede e infraestrutura Linux.

🛠️ Tecnologias e Ferramentas

SO Endpoint: CachyOS (Arch-based) - Monitoramento de firewall (UFW) e auditoria.
Coletor Local: Raspberry Pi 2 (Arquitetura ARMv7 32-bit).
Ingestão de Logs: Syslog-ng (Configurado como servidor central de logs via UDP/514).
Log Forwarder: Grafana Promtail (Binários customizados para 32-bit).
SaaS/Cloud: Grafana Cloud (Loki & Explore).
Copiloto de Engenharia: Gemini (Google AI) - Utilizado para auxílio em troubleshooting avançado, otimização de scripts e depuração de erros de arquitetura.

<img width="950" height="522" alt="01-erro-arquitetura-32bit" src="https://github.com/user-attachments/assets/f7f1bdc8-2862-43a3-8c06-aa687641d8df" />


📐 Arquitetura da Solução

A arquitetura foi desenhada para simular um ambiente corporativo onde dispositivos de borda (Edge) coletam dados sensíveis e os encaminham para uma camada de análise centralizada.
Geração: Eventos de segurança (bloqueios de IPs, acessos SSH) são gerados no CachyOS.
Concentração: O Raspberry Pi atua como um Syslog Gateway, recebendo e filtrando os dados.
Encaminhamento: O Promtail realiza o "parsing" e envia os logs via API para o Grafana Cloud.

<img width="958" height="730" alt="02-configuracao-access-policy" src="https://github.com/user-attachments/assets/a5ca3edf-886b-4d70-a0be-20c76aba9016" />


🛡️ Desafios Técnicos & Aprendizado (Cybersecurity Focus)

Este laboratório foi fundamental para o meu desenvolvimento em Cybersecurity, permitindo enfrentar cenários reais de erro:
Troubleshooting de Arquitetura: Resolução do erro status=203/EXEC através da identificação de incompatibilidade de binários (64-bit vs 32-bit), corrigida com a extração e configuração manual do Promtail para ARMv7.
IAM e Segurança de API: Com o auxílio do Gemini, implementamos o conceito de Least Privilege (Privilégio Mínimo) criando Access Policies customizadas no Grafana Cloud, limitando o token do Raspberry Pi apenas ao escopo de escrita (logs:write).
Análise de Logs em Tempo Real: Configuração de queries no Grafana Loki para identificar padrões de tráfego e possíveis vetores de ataque no firewall.

<img width="958" height="730" alt="03-servico-promtail-ativo" src="https://github.com/user-attachments/assets/06a59571-f62d-43dc-8ea4-582b32979409" />


📈 Resultado Final

O projeto culminou em um dashboard funcional onde é possível auditar cada tentativa de acesso à rede local de forma remota e segura.
Status do Projeto: Concluído com sucesso. Próximo Objetivo: Implementação de regras de alertas automáticos via Discord/Telegram para eventos críticos.

<img width="1916" height="834" alt="04-dashboard-final-grafana" src="https://github.com/user-attachments/assets/d10cb504-5dbe-4e89-b75d-6cc7a2126c9f" />


💡 Nota de Rodapé Técnica

O processo de desenvolvimento contou com o auxílio da IA Gemini, que atuou como um mentor técnico na depuração de logs do sistema (journalctl) e na estruturação de políticas de segurança. Este projeto reforça meu compromisso em dominar as ferramentas mais modernas de Cibersegurança e Observabilidade.
