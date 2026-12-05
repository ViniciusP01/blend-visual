# Blend Visual: site da agência

Site institucional da **Blend Visual**, uma agência de edição de vídeo que atende criadores de conteúdo, marcas e corretores de imóveis.

**No ar:** [blendvisual.com.br](https://blendvisual.com.br/)

![Página inicial do site da Blend Visual](imagens/hero.jpg)

> O código é do cliente e fica privado. Este repositório mostra o projeto: o objetivo, as decisões e o que eu desenvolvi.

---

## O problema

A agência precisava de um site que vendesse o próprio trabalho. Quem edita vídeo é avaliado pelo vídeo, então o portfólio tinha que aparecer logo de cara, carregar rápido e levar o visitante direto para o contato.

O público também é internacional, por isso o site precisava estar em inglês e em português.

## A solução

Uma página única, feita para o visitante ver o trabalho primeiro e falar com a agência depois:

- **Topo com vídeo de fundo** e chamada para começar um projeto
- **Showreel de 20 segundos** com o estilo de edição da agência
- **Portfólio em vídeo:** cada trabalho abre num modal com som
- **Serviços por categoria** (Reels, Imóveis, YouTube, Motion Design), cada uma levando aos vídeos daquela categoria
- **Processo em 4 etapas:** briefing, envio do material, edição, revisão e entrega
- **Prova social** com os clientes atendidos
- **Contato direto** por WhatsApp e e-mail, com botão de copiar o endereço
- **Dois idiomas** (EN/PT), com troca no topo da página

## Telas

![Portfólio em vídeo](imagens/work.jpg)

| Showreel | Serviços |
|---|---|
| ![Showreel de 20 segundos](imagens/showreel.jpg) | ![Serviços por categoria](imagens/services.jpg) |

## Arquitetura

```mermaid
flowchart LR
    V[Visitante] --> S[Página única<br/>blendvisual.com.br]
    S --> H[Topo + vídeo de fundo]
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

- **Vídeos leves:** cada vídeo tem uma imagem de capa (poster), então a página aparece antes de o vídeo terminar de carregar.
- **Página única com âncoras:** o menu leva direto a cada seção, sem recarregar a página.
- **Modal de vídeo:** o visitante assiste sem sair da página e volta para onde estava.

## Stack

HTML · CSS · JavaScript

## O que eu fiz

- Estrutura, layout e responsividade
- Portfólio em vídeo com modal
- Versão bilíngue (EN/PT)
