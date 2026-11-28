# Rea: triagem de compatibilidade e proveniência do upstream

Fork sem commits exclusivos; 2.338 commits atrás da main original (`8e057e08`). [rea-agents-6.10.1](https://github.com/morluto/rea/releases/tag/rea-agents-6.10.1) está 521 commits à frente do fork. Linhagem: [morluto/rea](https://github.com/morluto/rea), licença MIT.

## Aproveitar como referência
- Relatórios que identificam claramente arquivo, ferramenta, versão e contexto do resultado (Evidence v2). Isso permite distinguir observação de inferência. Avaliar primeiro o formato, com metadados inteiramente fictícios.
- Exportação padronizada de inventário de dependências (SBOM/CycloneDX) como ideia defensiva para documentar os próprios artefatos. Manter origem e atribuição. Validar somente leitura em artefatos próprios e inofensivos, sem instalar integrações.

## Não trazer agora
Não atualizar a main em bloco nem ativar agentes, MCP, registro do cliente ou recursos de depuração automaticamente. A mudança de contrato de Evidence e o volume de mudanças pedem compatibilidade explícita com relatórios existentes, escopo de permissões, revisão de dependências e rollback. Nenhum binário, alvo externo ou fluxo de exploração faz parte da avaliação.
