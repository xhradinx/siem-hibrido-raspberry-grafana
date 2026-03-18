🚀 SIEM Híbrido: Raspberry Pi 2 + Grafana Cloud + CachyOS
Este projeto demonstra a implementação de um sistema de Gerenciamento de Eventos e Informações de Segurança (SIEM), integrando hardware local legado com inteligência em nuvem. O objetivo principal foi consolidar conhecimentos práticos em Cybersecurity, monitoramento de rede e infraestrutura Linux.

🛠️ Tecnologias e Ferramentas
SO Endpoint: CachyOS (Arch-based) - Monitoramento de firewall (UFW) e auditoria.
Coletor Local: Raspberry Pi 2 (Arquitetura ARMv7 32-bit).
Ingestão de Logs: Syslog-ng (Configurado como servidor central de logs via UDP/514).
Log Forwarder: Grafana Promtail (Binários customizados para 32-bit).
SaaS/Cloud: Grafana Cloud (Loki & Explore).
Copiloto de Engenharia: Gemini (Google AI) - Utilizado para auxílio em troubleshooting avançado, otimização de scripts e depuração de erros de arquitetura.

📐 Arquitetura da Solução
A arquitetura foi desenhada para simular um ambiente corporativo onde dispositivos de borda (Edge) coletam dados sensíveis e os encaminham para uma camada de análise centralizada.
Geração: Eventos de segurança (bloqueios de IPs, acessos SSH) são gerados no CachyOS.
Concentração: O Raspberry Pi atua como um Syslog Gateway, recebendo e filtrando os dados.
Encaminhamento: O Promtail realiza o "parsing" e envia os logs via API para o Grafana Cloud.

🛡️ Desafios Técnicos & Aprendizado (Cybersecurity Focus)
Este laboratório foi fundamental para o meu desenvolvimento em Cybersecurity, permitindo enfrentar cenários reais de erro:
Troubleshooting de Arquitetura: Resolução do erro status=203/EXEC através da identificação de incompatibilidade de binários (64-bit vs 32-bit), corrigida com a extração e configuração manual do Promtail para ARMv7.
IAM e Segurança de API: Com o auxílio do Gemini, implementamos o conceito de Least Privilege (Privilégio Mínimo) criando Access Policies customizadas no Grafana Cloud, limitando o token do Raspberry Pi apenas ao escopo de escrita (logs:write).
Análise de Logs em Tempo Real: Configuração de queries no Grafana Loki para identificar padrões de tráfego e possíveis vetores de ataque no firewall.

📈 Resultado Final
O projeto culminou em um dashboard funcional onde é possível auditar cada tentativa de acesso à rede local de forma remota e segura.
Status do Projeto: Concluído com sucesso. Próximo Objetivo: Implementação de regras de alertas automáticos via Discord/Telegram para eventos críticos.

💡 Nota de Rodapé Técnica
O processo de desenvolvimento contou com o auxílio da IA Gemini, que atuou como um mentor técnico na depuração de logs do sistema (journalctl) e na estruturação de políticas de segurança. Este projeto reforça meu compromisso em dominar as ferramentas mais modernas de Cibersegurança e Observabilidade.
