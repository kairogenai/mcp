# Receitas Públicas de Marketing da KAIROGEN (PT-BR)

> **Idiomas:** **Português (PT-BR)** · [English](PUBLIC-RECIPES.en.md) · [Español (LATAM)](PUBLIC-RECIPES.es.md)

Catálogo público das **43 receitas criativas e de marketing** (`KAIROGEN SUPER POWERS`) servidas pelo servidor MCP oficial da [KAIROGEN](https://kairogen.ai) ([página do MCP](https://kairogen.ai/mcp-imagem-e-video)). Gere imagens **4K**, vídeos, locuções, trilhas e campanhas completas **no seu Claude ou ChatGPT** (use a sua conta), além de Cursor, Windsurf e Antigravity, combinando 53+ modelos de imagem, vídeo e áudio.

## Como conectar e usar

Use o endpoint correto para o seu cliente (use a sua conta via OAuth 2.0, sem copiar chaves de API):

- **Claude.ai, Claude Code, Cursor, Windsurf, Antigravity:** `https://mcp.kairogen.ai/mcp` (ferramenta `superpowers` ou prompt MCP `/mcp__kairogen__<slug>`).
- **ChatGPT (App publicado ou Custom Connector):** `https://mcp.kairogen.ai/openai/mcp` (ferramenta `get_marketing_recipe`).

Você pode acionar qualquer receita digitando o **comando slash** direto no chat (por exemplo, `/10-anuncios`, `/fabrica-de-ugc`, `/catalogo`, `/derreter`) ou pedindo pelo slug da receita. Antes de qualquer geração paga, o servidor consulta o saldo e estima os créditos em tempo real via `estimate_cost`.

---

## 1. Início e Roteamento (`start`)

| Slug | Receita | O que entrega | Comandos slash |
|---|---|---|---|
| `comece-aqui` | **Comece aqui** | Menu interativo das receitas da KAIROGEN: apresenta os fluxos disponíveis para o seu objetivo e roda uma demonstração prática na hora. | `/cardapio`, `/comece-aqui`, `/super-powers`, `/superpowers` |
| `roteador-de-modelos` | **Roteador de modelos** | Seleciona automaticamente o melhor modelo 4K de imagem, vídeo ou áudio do catálogo da KAIROGEN quando você descreve o pedido sem especificar um modelo. | *(roteamento automático)* |

## 2. Anúncios e Campanhas (`ads`)

| Slug | Receita | O que entrega | Comandos slash |
|---|---|---|---|
| `anuncio-estatico-meta` | **Anúncio estático para Meta** | Criativo estático editorial 4K pronto para Meta Ads, Instagram e TikTok, com headline diagramada na arte e copy pronta para publicar. | `/10-anuncios`, `/anuncio-especialista`, `/anuncio-lancamento`, `/app`, `/beneficios`, `/editorial`, `/evento`, `/foto-real`, `/imovel`, `/meme`, `/oferta`, `/pergunta`, `/problema-solucao`, `/produto-heroi`, `/tipografico` |
| `variacoes-de-anuncio` | **Variações de anúncio** | Novas versões de um anúncio vencedor: novos ganchos, ângulos visuais, proporções e públicos para escala e testes A/B. | `/cenarios`, `/formatos`, `/ganchos-novos`, `/lote`, `/titulos` |
| `campanha-completa` | **Campanha completa** | A partir de uma única foto real do produto, monta um kit completo de lançamento: fotos 4K, criativos estáticos, carrossel, vídeo curto e legendas. | `/campanha-sazonal`, `/kit-express`, `/lancamento`, `/promocao` |
| `black-friday` | **Black Friday** | Campanha completa de Black Friday e Cyber Monday com a oferta real da marca: nome da campanha, aquecimento, oferta principal, última chance, Reels e calendário. | `/black-friday`, `/esquenta`, `/oferta-black`, `/ultima-chance`, `/cyber-monday`, `/reels-black`, `/cupom-black`, `/nome-da-campanha` |
| `comercial-de-tv` | **Comercial de TV** | Transforma a foto do produto em um comercial de 15 a 30 segundos com roteiro, decupagem de planos, locução em português e trilha sonora. | `/comercial-anos-90`, `/comercial-epico`, `/comercial-luxo`, `/comercial-minimalista`, `/comercial-sabor`, `/comercial-varejo` |
| `jingle-da-marca` | **Jingle da marca** | Jingle original cantado em português com letra sobre a sua marca ou oferta, em múltiplos gêneros musicais brasileiros, com videoclipe opcional. | `/jingle-axe`, `/jingle-forro`, `/jingle-funk`, `/jingle-mpb`, `/jingle-pagode`, `/jingle-piseiro`, `/jingle-radio-80`, `/jingle-rock`, `/jingle-sertanejo` |

## 3. Fotos de Produto, Marca e Ambientes (`photos`)

| Slug | Receita | O que entrega | Comandos slash |
|---|---|---|---|
| `fotos-de-produto` | **Fotos de produto** | Packshots de estúdio e fotos lifestyle em 4K preservando fielmente rótulo, tipografia, cores e geometria da embalagem original. | `/foto-de-delivery`, `/fundo-branco`, `/galeria-marketplace`, `/ensaio`, `/lifestyle`, `/sazonal`, `/na-mao` |
| `kit-da-marca` | **Kit da marca** | Estrutura a ficha visual e estratégica da marca (paleta, tom de voz, público e produto) reaproveitada pelas demais receitas, além de aplicações 3D do logo. | `/ficha`, `/logo-3d`, `/mockup-do-logo` |
| `editar-imagem` | **Editar imagem** | Ajustes localizados em imagens 4K enviadas ou geradas: troca de fundo, objeto, roupa, iluminação, texto ou proporção preservando o restante da cena. | `/corrigir-texto`, `/formato-stories`, `/remover`, `/trocar-fundo`, `/trocar-roupa` |
| `provador-virtual` | **Provador virtual** | Veste roupas ou acessórios reais da loja em modelos virtuais realistas para e-commerce, catálogo, lookbook e geração em lote. | `/3-corpos`, `/catalogo`, `/lookbook`, `/me-veste`, `/passar-a-ferro`, `/modelo-virtual`, `/catalogo-em-lote` |
| `imagens-para-site-e-posts` | **Imagens para site e posts** | Banco de imagens 4K autoral para a marca: hero de landing page, capas de blog, fundos com respiro para texto e mockups de interface. | `/capa-de-blog`, `/fundo-com-espaco`, `/hero`, `/mockup-de-tela`, `/post-de-apoio`, `/site-completo` |
| `ambientes-e-imoveis` | **Ambientes e imóveis** | Virtual staging imobiliário e arquitetura: mobiliar salas vazias, testar estilos de decoração, humanizar plantas, fachadas noturnas e tour em vídeo. | `/3-estilos`, `/de-noite`, `/decorar`, `/planta-humanizada`, `/reforma`, `/render-realista`, `/tour` |
| `antes-e-depois` | **Antes e depois** | Transformações visuais em imagem 4K e vídeo: reforma relâmpago, vitrine renovada, transição dia para noite e esboço para foto real. | `/reforma-relampago`, `/bagunca-para-organizado`, `/carro-customizado`, `/dia-para-noite`, `/esboco-para-real`, `/estacoes`, `/jardim`, `/vitrine-nova` |
| `marca-do-zero` | **Marca do zero** | Criação expressa de identidade para um novo negócio ou produto: naming, conceito, paleta de cores, logotipo e mockups realistas em 4K. | `/logo`, `/marca-do-zero`, `/mockups` |

## 4. Moda e E-commerce de Vestuário (`fashion`)

| Slug | Receita | O que entrega | Comandos slash |
|---|---|---|---|
| `peca-fiel` | **Peça fiel** | Trava a fidelidade técnica de roupas e calçados: extrai ficha construtiva da peça, gera ângulos de aprovação e confere costuras e estampas em zoom. | `/peca-fiel`, `/conferir-peca`, `/dna-da-peca`, `/angulos-da-peca`, `/checar-drift` |
| `reels-da-peca` | **Reels da peça** | Gera Reels de moda em 3 takes contínuos com modelo vestindo a peça da loja, mantendo caimento, cor e detalhes idênticos do início ao fim. | `/reels-da-peca`, `/desfile`, `/detalhe-em-movimento`, `/tecido-ao-vento` |
| `estampa-exclusiva` | **Estampa exclusiva** | Desenvolve estampas têxteis autorais para coleções, aplica no caimento da peça e exporta módulo rapport corrido pronto para estamparia. | `/estampa`, `/estampa-na-peca`, `/estampa-corrida` |
| `moda` | **Pacote moda** | Fluxo completo para marcas e lojas de roupa: transforma a foto de uma peça na campanha inteira da coleção (catálogo, lookbook e Reels). | `/moda`, `/colecao-completa` |

## 5. Pessoas, Retratos e Personagens (`people`)

| Slug | Receita | O que entrega | Comandos slash |
|---|---|---|---|
| `influenciador-virtual` | **Influenciador virtual** | Cria uma persona consistente com rosto fixo para protagonizar posts, Reels, reviews e anúncios recorrentes da marca. | `/criar-persona`, `/folha-de-personagem`, `/mesma-pessoa`, `/persona-esquisita`, `/persona-falando`, `/selfie-no-espelho`, `/semana-de-posts` |
| `ensaio-com-seu-rosto` | **Ensaio com seu rosto** | Retratos corporativos, fotos para LinkedIn, posicionamento de marca pessoal e ensaios em 4K a partir de selfies reais mantendo a fisionomia. | `/casal`, `/linkedin`, `/marca-pessoal`, `/3-profissoes`, `/tematico` |
| `mascote-e-personagem` | **Mascote e personagem** | Criação de mascote 3D ou personagem ilustrado consistente com folha de ângulos, cenas de campanha, tirinhas e vlogs animados. | `/criar-mascote`, `/mascote-animado`, `/mascote-em-cena`, `/meu-pet-mascote`, `/tirinha`, `/vlog-do-mascote` |
| `foto-antiga-viva` | **Foto antiga viva** | Restauração em alta definição, colorização realista e animação sutil de fotografias antigas de família. | `/colorir`, `/dar-vida`, `/encontro`, `/restaurar`, `/revelar` |
| `pet-estrela` | **Pet estrela** | Ensaios temáticos em 4K, versão personagem, figurinhas e vídeos divertidos falando em português a partir da foto do seu pet. | `/pet-ensaio`, `/pet-falando`, `/pet-figurinha`, `/pet-humano`, `/pet-personagem` |

## 6. Vídeo, UGC e Áudio (`video`)

| Slug | Receita | O que entrega | Comandos slash |
|---|---|---|---|
| `ugc-com-ia` | **UGC com IA** | Vídeos estilo cliente real falando do produto para a câmera com roteiro persuasivo, atuação natural e fala em português. | `/fabrica-de-ugc`, `/especialista`, `/fala-essa-foto`, `/pov`, `/reacao`, `/ugc-realista`, `/tutorial`, `/ugc-unboxing`, `/review` |
| `video-de-produto` | **Vídeo de produto** | Vídeos curtos de produto em movimento para Reels, TikTok Shop e e-commerce gerados diretamente da foto da embalagem. | `/em-uso`, `/packshot`, `/tela-do-app`, `/textura`, `/tiktok-shop`, `/unboxing` |
| `dublar-video` | **Dublar vídeo** | Dublagem multilíngue, tradução para mercados globais, narração profissional, clonagem vocal consentida e troca de voz em vídeos. | `/clonar-minha-voz`, `/lancar-fora`, `/narrar`, `/poliglota`, `/trocar-voz` |
| `animar-imagem` | **Animar imagem** | Dá movimento cinematográfico natural a qualquer foto, arte de anúncio, logotipo ou ilustração estática. | `/brilho-no-logo`, `/cinemagraph`, `/empurrao-lento`, `/foto-viva`, `/parallax`, `/vapor-e-gotas`, `/voo-de-drone` |
| `video-cinematografico` | **Vídeo cinematográfico** | Cenas de B-roll, aberturas, trailers e curtas de múltiplos planos com continuidade visual guiada por storyboard. | `/abertura`, `/b-roll`, `/curta`, `/drone`, `/fundo-de-site`, `/timelapse`, `/trailer` |
| `novelinha-com-personagens` | **Novelinha com personagens** | Minisséries episódicas em que produtos ou objetos ganham vida como personagens 3D carismáticos dialogando em português. | `/novela-heroi`, `/novela-romance`, `/novela-traicao`, `/novela-vilao` |
| `editar-video` | **Editar vídeo** | Substitui objetos, roupas, produtos, pessoas ou estilo visual dentro de um vídeo existente, ou estende a duração da cena. | `/desenho`, `/estender`, `/massinha`, `/quadrinho`, `/trocar`, `/trocar-pessoa`, `/trocar-produto`, `/video-anime` |

## 7. Redes Sociais e Conteúdo (`social`)

| Slug | Receita | O que entrega | Comandos slash |
|---|---|---|---|
| `post-de-marca` | **Post de marca** | Post orgânico do dia com direção de arte 4K limpa, impacto visual imediato e legenda pronta (novidade, aviso, dica, resultado, data ou bastidor). | `/post-novidade`, `/post-aviso`, `/post-resultado`, `/post-dica`, `/post-meme`, `/post-data`, `/post-bastidor`, `/post-pergunta` |
| `carrossel-instagram` | **Carrossel do Instagram** | Sequência completa de carrossel com capa magnética, slides coesos com tipografia legível e legenda estruturada para retenção. | `/capa`, `/carrossel-lancamento`, `/case`, `/comparativo`, `/dicas`, `/erros`, `/historia`, `/mito-verdade`, `/passo-a-passo`, `/perguntas`, `/processo`, `/so-fundos` |
| `thumbnail-youtube` | **Thumbnail do YouTube** | Thumbnails 16:9 em 4K de alto CTR com expressão facial, contraste forte, texto curto e variações para testes de clique, além de capas de Shorts. | `/16-conceitos`, `/banner-canal`, `/capa-shorts`, `/emocoes`, `/thumb`, `/trocar-texto` |
| `calendario-de-conteudo` | **Calendário de conteúdo** | Planejamento editorial semanal ou mensal com pautas estratégicas, formatos variados e peças visuais já geradas. | `/30-ideias`, `/data-comemorativa`, `/mes`, `/semana-pronta` |

## 8. Trends e Efeitos Virais (`trends`)

| Slug | Receita | O que entrega | Comandos slash |
|---|---|---|---|
| `efeitos-virais` | **Efeitos virais** | Transforma uma foto em vídeo com efeitos virais prontos: derreter, estátua gigante, clones, bullet time, zoom espacial e pintura viva. | `/derreter`, `/pintura-viva`, `/estatua-gigante`, `/clones`, `/bullet-time`, `/zoom-da-terra`, `/anime-transformacao`, `/blocos-de-montar`, `/encolher`, `/gigante`, `/mini-eu`, `/sumir`, `/tempo-parado`, `/virar-brinquedo`, `/virar-desenho` |
| `efeitos-de-produto` | **Efeitos de produto** | Comerciais de impacto visual em um comando: produto gigante na cidade, splash, líquido envolvendo, explosão de ingredientes e levitação. | `/gigante-na-cidade`, `/liquid-wrap`, `/explosao-de-ingredientes`, `/splash`, `/comercial-retro`, `/360-estudio`, `/desmontagem`, `/fabrica-do-produto`, `/levitacao`, `/unboxing-magico`, `/vitrine-de-luxo` |
| `danca-da-trend` | **Dança da trend** | Faz a pessoa, o pet ou o mascote de uma foto reproduzir a coreografia ou os gestos de um vídeo de referência com KAIROCLONE. | *(acionada por pedido direto ou slug `danca-da-trend`)* |
| `bonequinho-colecionavel` | **Bonequinho colecionável** | Transforma pessoa, pet ou produto em action figure embalado na caixa blister, boneco de vinil ou miniatura colecionável em 4K. | `/boneco-de-vinil`, `/bonequinho-na-caixa`, `/bonequinho-vivo`, `/miniatura`, `/produto-miniatura` |
| `asmr-de-produto` | **ASMR de produto** | Vídeos hipnóticos do produto recriado em vidro, chocolate ou gelatina sendo fatiado ou prensado com áudio ASMR sincronizado. | `/asmr-chocolate`, `/asmr-corte`, `/asmr-prensa`, `/asmr-vidro` |
| `estilos-artisticos` | **Estilos artísticos** | Reestiliza fotos e selfies em animação 3D, anime clássico, claymation, tricô, capa de revista, HQ ou estética de décadas passadas. | `/anime`, `/anos-60`, `/anos-70`, `/anos-80`, `/anos-90`, `/capa-de-revista`, `/caricatura`, `/claymation`, `/dentro-da-pintura`, `/desenho-3d`, `/trico` |
| `cena-impossivel` | **Cena impossível** | Coloca você ou seu pet em cenários épicos e cinematográficos mantendo a identidade: astronauta, salto de paraquedas, ação ou viagem no tempo. | `/astronauta`, `/beira-do-predio`, `/cena-de-acao`, `/montado-num-dinossauro`, `/outra-profissao`, `/paraquedas`, `/viagem-no-tempo` |
