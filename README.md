# Blend Visual

Site da Blend Visual, uma agência de edição de vídeo que atende criadores de conteúdo, marcas e corretores de imóveis.

Site no ar: [blendvisual.com.br](https://blendvisual.com.br/)

![Página inicial do site da Blend Visual](imagens/hero.jpg)

O código pertence ao cliente e não é público. Este repositório descreve o projeto e a minha parte nele.

## O que o cliente pediu

Um site que mostrasse os vídeos da agência logo de cara, carregasse rápido e levasse o visitante ao contato. Parte do público é de fora do Brasil, então o site precisava de versão em inglês e em português.

## Como ficou

É uma página única. O topo tem vídeos em destaque e o botão para começar um projeto. Logo abaixo vêm um showreel de 20 segundos e o portfólio, em que cada vídeo abre num modal com som.

Os serviços estão divididos em Reels, Imóveis, YouTube e Motion Design, e cada categoria leva aos vídeos dela. Depois aparecem o processo de trabalho em 4 etapas, os clientes atendidos e o contato por WhatsApp e e-mail, com um botão que copia o endereço. O idioma troca no topo da página.

## Telas

![Portfólio em vídeo](imagens/work.jpg)

| Showreel | Serviços |
|---|---|
| ![Showreel de 20 segundos](imagens/showreel.jpg) | ![Serviços por categoria](imagens/services.jpg) |

## Arquitetura

```mermaid
flowchart LR
    V[Visitante] --> S[Página única<br/>blendvisual.com.br]
    S --> H[Topo + vídeos]
    S --> R[Showreel]
    S --> P[Portfólio em vídeo<br/>modal com som]
    S --> SV[Serviços por categoria]
    S --> I18N[Troca de idioma EN/PT]
    P --> C[Contato]
    SV --> C
    C --> W[WhatsApp]
    C --> E[E-mail]
```

## Decisões técnicas

- Cada vídeo tem uma imagem de capa, então a página aparece antes de o vídeo carregar.
- O menu usa âncoras e leva direto a cada seção, sem recarregar a página.
- O vídeo abre num modal, e quem fecha o modal volta para o mesmo ponto da página.

## Stack

HTML, CSS e JavaScript.

## Minha parte

- Estrutura, layout e responsividade
- Portfólio em vídeo com modal
- Versão bilíngue (EN/PT)
