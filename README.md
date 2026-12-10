# Hands On de Natal | Santeliê Dental Class

Landing page estática (sem build) do curso de 22/12/2026.

## Publicar na Vercel
Add New > Project > importar este repositório > Framework Preset: Other > Deploy.

## Configurar
No topo do `index.html`, em `window.CONFIG`:
- `pixelId`: Meta Pixel instalado direto na página (PageView em todas as visitas e `Lead` no envio do formulário). Se mais tarde usar GTM, deixe só um dos dois ativo para não contar em dobro
- `gtmId`: contêiner do Google Tag Manager (vazio = sem rastreamento)
- `whatsapp`: número que recebe as inscrições
- `encerraEm`: a partir dessa data a página passa a captar interesse em próximas turmas

No ar em https://santelie.com.br/hands-on (espelho: https://hands-on-santelie.vercel.app). A rota /hands-on e a pasta /assets são servidas por rewrite no projeto `santelie` da Vercel. Se mudar o domínio, atualizar `og:url` e `og:image`.

## Eventos no dataLayer
- `lead_form_submit` (conversão principal; parâmetro `momento`)
- `cta_click` (`cta_local`)
- `whatsapp_click` (`cta_local`)
- `mapa_click`

## Variações do título
- padrão: `/`
- `/?v=substrato`
- `/?v=resina`

`utm_content` entra na mensagem do WhatsApp como "Ref".

## Ícone de aba
Os ícones estão em `assets/` (`favicon.ico`, `favicon-32.png`, `icon-192.png`, `apple-touch-icon.png`) e são o monograma "S" da Santeliê. As tags `<link rel="icon">` ficam no `<head>` do `index.html`. O padrão para as demais páginas está no README do repositório `santelie`.
