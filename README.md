# UTI das Chaves — site

Site estático (HTML puro) do chaveiro UTI das Chaves, em Cascavel/PR.
Domínio: https://utidaschaves.com.br/

## Estrutura
- `index.html` — página inicial
- `<servico>/index.html` — 10 páginas de serviço (URLs usadas nos anúncios do Google Ads)
- `politica-de-privacidade/` — exigida pelo Google Ads
- `robots.txt` e `sitemap.xml`

Não há build: basta publicar o conteúdo da raiz do repositório.

## Publicação
1. Subir os arquivos na hospedagem (ou ligar este repositório à Vercel/Netlify), com HTTPS.
2. Google Search Console: verificar o domínio, enviar `sitemap.xml` e pedir indexação da home.
3. Perfil da Empresa no Google com o mesmo nome, endereço e telefone do site.
4. No GTM, criar as conversões do Google Ads a partir dos eventos `click_whatsapp` e `click_ligar`.
5. Apontar o URL final de cada grupo de anúncio para a página do serviço correspondente.

## Pendente com o cliente
- Endereço completo com número e CEP (igual ao Perfil da Empresa)
- Confirmar atendimento 24h e taxa noturna/fim de semana
- Tempo médio de chegada
- Nota no Google
- Lista real de bairros atendidos
- Fotos reais (serviços, equipe, veículo)
- Preço da afiação de facas (fase 3)
