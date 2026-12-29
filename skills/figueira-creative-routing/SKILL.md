---
name: figueira-creative-routing
description: Select and use upstream design references and animation skills for websites, landing pages, illustrations and video; prefer existing runtimes and avoid unnecessary infrastructure.
---
# Creative routing
Use this skill when designing websites, UI motion, explainer videos or procedural artwork. Read the relevant upstream README and SKILL.md before use. Do not execute unreviewed third-party scripts. Pin a reviewed revision before installation; preserve upstream license and asset restrictions. Never expose credentials or customer data to an external service without authorization.
## Design references
- https://tabbied.com — editable site templates and patterns; verify the template's commercial terms before use.
- https://landdding.com — visual research by color; use as inspiration, not as permission to copy third-party designs.
- https://github.com/LottieFiles/motion-design-skill — UI motion guidance; use alongside existing web design skills, respect reduced motion and performance.
## Animation routing
| Need | Upstream | Runtime |
|---|---|---|
| Whiteboard explainer | https://github.com/ToBeWin/HandDraw-Skill | Node, Remotion, FFmpeg; optional Edge TTS |
| Character animation | https://github.com/JohnHeibel/ClaudeAnimationBase | p5.js/browser, Node for rendering |
| Procedural illustration | https://github.com/cloveric/claude-drawing-skill | Python, numpy, Pillow |
| Illustration and animated films | https://github.com/alexgreensh/anidoodle | upstream plugin/runtime |
| Retro collage | https://github.com/LunaAI519/motion-skill | Nano Banana and Kling; paid calls require approval |
| Mathematical animation | https://github.com/adithya-s-k/manim_skill | Python, Manim and rendering dependencies |
| Canvas animation and audio | https://github.com/iart-ai/javascript-animation-skills | JavaScript/browser and export runtime |
| Clone and verify an existing animation (site, video, gif, Lottie) frame by frame | https://github.com/NiazMorshed2007/reanimate (MIT; reviewed revision `3f7a55a2986a84ca2173e86ee9127eefe31d046d`) | Bun >= 1.1, Playwright Chromium, static ffmpeg (~250 MB on first run); install with `ops/gitops/ensure-reanimate-skill.sh` from `tuco-gui/figueira-marketing-automation`; copy motion, never third-party brand, text or assets |
| Artistic explainers | https://github.com/alchaincyf/huashu-art-motion | upstream Canvas/rendering tools; demo characters excluded from commercial reuse |
## Execution policy
GitHub is the reference store, not a renderer. Read this file via repository connector or HTTPS when native skills are unavailable. Coding agents may use native skill discovery or a reviewed local checkout. Prefer current sandbox or existing authorized rendering service; do not provision servers or use GitHub Actions by default. For text-only agents, return a storyboard or handoff to an authorized executor rather than claim a render. Verify output dimensions, audio sync, brand consistency, accessibility, rights and actual file availability before delivery. Do not use a paid generation API without explicit budget approval. Never report installation or execution without evidence.

## Figueira — padrão obrigatório de landing pages (28/11/2026)
- CTAs sem setas decorativas/indicativas, com texto centralizado em todos os botões; dimensionar e centralizar botões no contexto da seção. Usar contraste cromático conforme paleta do cliente e legibilidade, validando contraste WCAG AA (4,5:1 para texto comum; 3:1 para texto grande e controles). Não usar apenas cor para comunicar estado.
- Centralizar itens de faixas de destaque, rótulos e flat icons em cards; manter consistência de espaçamento e hierarquia visual.
- Plantas, galerias e imagens: aproveitar largura disponível, preservar proporção e legibilidade original; ampliar em modal centralizado no viewport atual, sem saltar a rolagem, com fechamento acessível.
- Usar somente logotipos oficiais aprovados pelo cliente, variante adequada ao fundo, sem deformação; marca azul Realize sempre sobre branco. Rodapé com assinatura textual ‘Feito pela Figueira Marketing’ e link institucional.
- Pré-cadastros: preferir opções selecionáveis em perguntas de múltipla escolha; confirmar persistência e protocolo antes de abrir WhatsApp, nunca confundir abertura com envio. QA desktop/mobile e teste real de integração isolado antes de dizer concluído; sem campanhas antes de homologação.

- Carrosséis: nunca exibir botões textuais Anterior / Pausar / Próxima. Usar chevrons discretos à esquerda e à direita, centralizados verticalmente nas imagens, rotação por grupo visível e pausa automática em hover/foco; manter navegação por teclado e respeitar prefers-reduced-motion. Setas de navegação e de envio de mensagens não são setas decorativas de CTA.
- Alertas comerciais em landing pages, quando solicitados: disparar ao alcançar 666 px de rolagem, apenas uma vez por visita, com fechamento discreto e sem bloquear o conteúdo. Validar em desktop e celular.
- Zoom de mapas e plantas: preparar a imagem detalhada antes do hover, usar composição por transform e requestAnimationFrame, com mapeamento proporcional do cursor; evitar decodificar imagens pesadas ou recalcular layout a cada movimento. Validar fluidez real no navegador.


## HeyGen — voz e vídeo institucional Figueira (29/12/2026)
Para projetos **da própria Figueira Marketing ou do Guilherme**, utilize a carteira API institucional pelo Figueira Gateway já autorizado. Descubra `heygen_figueira__account_status`, `heygen_figueira__list_voices`, `heygen_figueira__list_avatars`, `heygen_figueira__estimate`, `heygen_figueira__generate`, `heygen_figueira__get_generation`. Não solicite a API key novamente: a credencial está no cofre, capability `HEYGEN_FIGUEIRA_API`. Não use essa carteira para clientes. Consulte [procedimento de acesso](https://github.com/tuco-gui/figueira-marketing-automation/blob/main/brain/04-tools/HEYGEN-ACCESS.md). Não gaste créditos na validação de conexão; geração somente quando autorizada e custo aprovado. Se a sessão não descobrir as novas tools, verifique `figueira_capabilities` e atualize a conexão MCP ou abra nova sessão. Não confunda quota do plugin HeyGen OAuth com saldo da API. 
