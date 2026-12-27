# Caroline Santos Odontologia — Website Profissional

Website profissional institucional desenvolvido para a clínica **Caroline Santos Odontologia**, localizada em Atibaia/SP. O projeto foca em alta performance, design responsivo moderno, acessibilidade e conversão de pacientes via canais diretos de atendimento.

## Principais Recursos

* **Design Responsivo & Mobile First:** Experiência fluida otimizada para smartphones, tablets e desktops.
* **Páginas Institucionais e Tratamentos:** Seções dedicadas para implantes dentários, próteses protocolo e enxertos ósseos.
* **Otimização para Mecanismos de Busca (SEO):** Estrutura semântica HTML5, sitemap XML, meta tags e configuração de indexação local.
* **Integração de Contato:** Botões e chamadas diretas para agendamento de consultas via WhatsApp e telefone.

## Tecnologias Utilizadas

* HTML5 Semântico
* CSS3 Moderno (Layout flexível e responsivo)
* JavaScript Puro (Vanilla JS)
* Apache (`.htaccess`) para roteamento e cache

## Licença & Propriedade Intelectual

**Todos os Direitos Reservados.**  
Copyright © 2026 Caroline Santos Odontologia.  
Desenvolvido por **Rodrigo Peçanha**.

O código-fonte e os recursos visuais contidos neste repositório são exibidos publicamente **exclusivamente para fins de demonstração de portfólio acadêmico e profissional**. Não é permitida a cópia, redistribuição ou uso comercial sem autorização prévia por escrito. Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.

## Histórico de Versões
### v1.0.4 - 2026-12-27
- Adicionado registro de ferramenta WebMCP (`navigator.modelContext.registerTool`) em `index.html`.
- Criadas páginas dedicadas `sobre.html` e `contato.html` com links no rodapé e no `sitemap.xml`.

### v1.0.3 - 2026-12-27
- Criada página `privacidade-e-termos.html` (LGPD e Termos de Uso) e adicionada ao `sitemap.xml`.
- Atualizados links do rodapé em `index.html` para incluir `Contato e Localização` e `Privacidade e Termos`.

### v1.0.2 - 2026-12-27
- Adicionado MCP Server Card em `.well-known/mcp/server-card.json` (SEP-1649).
- Adicionada diretiva `Content-Signal` no `robots.txt`.
- Configurados cabeçalhos `Link` (RFC 8288) e resposta `text/markdown` no `.htaccess`.
- Adicionado `@type: ["Dentist", "LocalBusiness"]` no Schema.org do `index.html`.

### v1.0.1 - 2026-12-27
- Adicionado `llms.txt` na raiz para otimização de leitura por IAs (GEO).
- Enriquecido Schema.org (`Dentist`) em `index.html` com `sameAs` (Instagram e Google Maps).
- Ajustada a hierarquia semântica do `<h1>` na página inicial para priorizar palavras-chave locais.
