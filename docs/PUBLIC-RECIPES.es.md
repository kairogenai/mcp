# Catálogo Público de Recetas de Marketing de KAIROGEN (Español LATAM)

> **Idiomas:** [Português (PT-BR)](PUBLIC-RECIPES.md) · [English](PUBLIC-RECIPES.en.md) · **Español (LATAM)**

Catálogo público de las **43 recetas creativas y de marketing** (`KAIROGEN SUPER POWERS`) incluidas en el servidor MCP oficial de [KAIROGEN](https://kairogen.ai) ([página del MCP](https://kairogen.ai/mcp-imagem-e-video)). Genera imágenes **4K**, videos, locuciones, música y campañas completas directamente **en tu propio Claude o ChatGPT** (usa tu propia cuenta), además de Cursor, Windsurf y Antigravity, con más de 53 modelos de inteligencia artificial de imagen, video y audio.

## Cómo conectar y activar las recetas

Conecta el endpoint correspondiente a tu asistente mediante OAuth 2.0 (sin copiar claves de API; usa tu propia cuenta de Claude o ChatGPT):

- **Claude.ai, Claude Code, Cursor, Windsurf, Antigravity:** `https://mcp.kairogen.ai/mcp` (herramienta `superpowers` o prompt MCP `/mcp__kairogen__<slug>`).
- **ChatGPT (App publicada o Custom Connector):** `https://mcp.kairogen.ai/openai/mcp` (herramienta `get_marketing_recipe`).

Activa cualquier flujo escribiendo su **comando slash** en el chat (por ejemplo `/10-anuncios`, `/fabrica-de-ugc`, `/catalogo`, `/derreter`) o indicando el slug de la receta. Antes de ejecutar cualquier generación con costo, el servidor cotiza los créditos en tiempo real con `estimate_cost`.

---

## 1. Inicio y Enrutamiento de Modelos (`start`)

| Slug | Receta | Qué entrega | Comandos slash |
|---|---|---|---|
| `comece-aqui` | **Empieza aquí (Menú)** | Menú interactivo de recetas de KAIROGEN: muestra los flujos disponibles según tu objetivo y ejecuta una demostración práctica al instante. | `/cardapio`, `/comece-aqui`, `/super-powers`, `/superpowers` |
| `roteador-de-modelos` | **Enrutador de modelos** | Elige automáticamente el mejor modelo 4K de imagen, video o audio del catálogo de KAIROGEN cuando describes lo que necesitas sin nombrar un modelo. | *(enrutamiento automático)* |

## 2. Anuncios Pagados y Campañas (`ads`)

| Slug | Receta | Qué entrega | Comandos slash |
|---|---|---|---|
| `anuncio-estatico-meta` | **Anuncio estático para Meta** | Creativos estáticos editoriales en 4K listos para Meta Ads, Instagram y TikTok, con titular integrado en el diseño y copy lista para publicar. | `/10-anuncios`, `/anuncio-especialista`, `/anuncio-lancamento`, `/app`, `/beneficios`, `/editorial`, `/evento`, `/foto-real`, `/imovel`, `/meme`, `/oferta`, `/pergunta`, `/problema-solucao`, `/produto-heroi`, `/tipografico` |
| `variacoes-de-anuncio` | **Variaciones de anuncio (A/B)** | Nuevas versiones de un anuncio ganador: ganchos visuales, ángulos, formatos y audiencias para escalar pruebas A/B. | `/cenarios`, `/formatos`, `/ganchos-novos`, `/lote`, `/titulos` |
| `campanha-completa` | **Campaña completa de lanzamiento** | A partir de una sola foto real del producto, produce un kit integral de lanzamiento: fotos 4K, anuncios, carrusel, video corto y textos. | `/campanha-sazonal`, `/kit-express`, `/lancamento`, `/promocao` |
| `black-friday` | **Black Friday y Cyber Monday** | Campaña promocional completa basada en tu oferta real: nombre de campaña, calentamiento, oferta central, última oportunidad, Reels y calendario. | `/black-friday`, `/esquenta`, `/oferta-black`, `/ultima-chance`, `/cyber-monday`, `/reels-black`, `/cupom-black`, `/nome-da-campanha` |
| `comercial-de-tv` | **Comercial de TV** | Convierte la foto de tu producto en un spot comercial de 15 a 30 segundos con guion, planos secuenciales, locución y banda sonora. | `/comercial-anos-90`, `/comercial-epico`, `/comercial-luxo`, `/comercial-minimalista`, `/comercial-sabor`, `/comercial-varejo` |
| `jingle-da-marca` | **Jingle de marca** | Jingle original cantado con letra personalizada sobre tu marca u oferta en diversos géneros musicales, con videoclip opcional. | `/jingle-axe`, `/jingle-forro`, `/jingle-funk`, `/jingle-mpb`, `/jingle-pagode`, `/jingle-piseiro`, `/jingle-radio-80`, `/jingle-rock`, `/jingle-sertanejo` |

## 3. Fotografía de Producto, Marca y Espacios (`photos`)

| Slug | Receta | Qué entrega | Comandos slash |
|---|---|---|---|
| `fotos-de-produto` | **Fotografía de producto 4K** | Packshots de estudio y fotos lifestyle en 4K que respetan fielmente la etiqueta, tipografía, colores y forma del envase original. | `/foto-de-delivery`, `/fundo-branco`, `/galeria-marketplace`, `/ensaio`, `/lifestyle`, `/sazonal`, `/na-mao` |
| `kit-da-marca` | **Kit de marca** | Define la ficha visual y estratégica de tu marca (paleta, tono, audiencia y producto) reutilizable en todas las recetas, además de logos 3D y mockups. | `/ficha`, `/logo-3d`, `/mockup-do-logo` |
| `editar-imagem` | **Edición precisa de imagen** | Ajustes localizados sobre imágenes 4K subidas o generadas: cambio de fondo, objetos, ropa, iluminación, texto o proporción sin alterar el resto. | `/corrigir-texto`, `/formato-stories`, `/remover`, `/trocar-fundo`, `/trocar-roupa` |
| `provador-virtual` | **Probador virtual y catálogo** | Viste modelos virtuales realistas con las prendas o accesorios reales de tu tienda para e-commerce, lookbooks, distintos cuerpos y catálogos por lote. | `/3-corpos`, `/catalogo`, `/lookbook`, `/me-veste`, `/passar-a-ferro`, `/modelo-virtual`, `/catalogo-em-lote` |
| `imagens-para-site-e-posts` | **Imágenes para web y blog** | Banco de imágenes 4K propio para tu marca: hero de sitio web, portadas de blog, fondos limpios para texto y mockups de pantalla. | `/capa-de-blog`, `/fundo-com-espaco`, `/hero`, `/mockup-de-tela`, `/post-de-apoio`, `/site-completo` |
| `ambientes-e-imoveis` | **Interiores e inmobiliaria** | Home staging virtual y arquitectura: amueblar espacios vacíos, probar estilos decorativos, humanizar planos, fachadas nocturnas y recorridos en video. | `/3-estilos`, `/de-noite`, `/decorar`, `/planta-humanizada`, `/reforma`, `/render-realista`, `/tour` |
| `antes-e-depois` | **Transformaciones antes y después** | Comparativas visuales en imagen 4K y video: remodelación exprés, nueva vidriera, paso de día a noche y de boceto a foto real. | `/reforma-relampago`, `/bagunca-para-organizado`, `/carro-customizado`, `/dia-para-noite`, `/esboco-para-real`, `/estacoes`, `/jardim`, `/vitrine-nova` |
| `marca-do-zero` | **Marca desde cero** | Creación integral de identidad para un nuevo negocio o línea de productos: nombre, concepto, paleta, logotipo y mockups 4K en minutos. | `/logo`, `/marca-do-zero`, `/mockups` |

## 4. Moda y E-commerce Textil (`fashion`)

| Slug | Receta | Qué entrega | Comandos slash |
|---|---|---|---|
| `peca-fiel` | **Prenda fiel (sin detalles inventados)** | Bloquea la fidelidad constructiva de ropa y calzado: ficha técnica de la prenda, vistas multiángulo de aprobación y verificación en zoom. | `/peca-fiel`, `/conferir-peca`, `/dna-da-peca`, `/angulos-da-peca`, `/checar-drift` |
| `reels-da-peca` | **Reels de la prenda** | Genera Reels de moda en 3 tomas continuas con modelo luciendo la prenda exacta de la tienda, conservando corte, caída y estampado de principio a fin. | `/reels-da-peca`, `/desfile`, `/detalhe-em-movimento`, `/tecido-ao-vento` |
| `estampa-exclusiva` | **Estampado textil exclusivo** | Diseña estampados propios para tu colección, los previsualiza aplicados sobre la prenda y entrega el módulo continuo listo para estampación. | `/estampa`, `/estampa-na-peca`, `/estampa-corrida` |
| `moda` | **Paquete moda para tiendas** | Flujo completo para tiendas de ropa: convierte la foto de una prenda en toda la campaña visual de la colección (catálogo, lookbook y Reels). | `/moda`, `/colecao-completa` |

## 5. Personas, Retratos y Personajes (`people`)

| Slug | Receta | Qué entrega | Comandos slash |
|---|---|---|---|
| `influenciador-virtual` | **Influencer virtual consistente** | Crea una persona virtual con rostro fijo para protagonizar publicaciones, Reels hablados y anuncios recurrentes de tu marca. | `/criar-persona`, `/folha-de-personagem`, `/mesma-pessoa`, `/persona-esquisita`, `/persona-falando`, `/selfie-no-espelho`, `/semana-de-posts` |
| `ensaio-com-seu-rosto` | **Sesión fotográfica con tu rostro** | Retratos corporativos, fotos para LinkedIn, marca personal y sesiones en pareja en 4K a partir de tu selfie manteniendo el parecido facial. | `/casal`, `/linkedin`, `/marca-pessoal`, `/3-profissoes`, `/tematico` |
| `mascote-e-personagem` | **Mascota de marca y personajes** | Diseña mascotas 3D o personajes ilustrados consistentes con hoja de vistas, escenas de campaña, historietas y vlogs animados. | `/criar-mascote`, `/mascote-animado`, `/mascote-em-cena`, `/meu-pet-mascote`, `/tirinha`, `/vlog-do-mascote` |
| `foto-antiga-viva` | **Restaurar y animar fotos antiguas** | Restauración en alta definición, colorización natural y animación sutil para fotografías familiares antiguas. | `/colorir`, `/dar-vida`, `/encontro`, `/restaurar`, `/revelar` |
| `pet-estrela` | **Mascota estrella** | Sesiones temáticas en 4K, versión personaje, stickers y videos hablados divertidos creados a partir de la foto de tu mascota. | `/pet-ensaio`, `/pet-falando`, `/pet-figurinha`, `/pet-humano`, `/pet-personagem` |

## 6. Video, UGC y Voz (`video`)

| Slug | Receta | Qué entrega | Comandos slash |
|---|---|---|---|
| `ugc-com-ia` | **Videos UGC con IA** | Videos estilo cliente real hablando del producto frente a cámara con guion de conversión, actuación natural y voz hablada realista. | `/fabrica-de-ugc`, `/especialista`, `/fala-essa-foto`, `/pov`, `/reacao`, `/ugc-realista`, `/tutorial`, `/ugc-unboxing`, `/review` |
| `video-de-produto` | **Video de producto en movimiento** | Clips dinámicos de producto para Reels, TikTok Shop y tiendas online generados directamente desde una foto del artículo. | `/em-uso`, `/packshot`, `/tela-do-app`, `/textura`, `/tiktok-shop`, `/unboxing` |
| `dublar-video` | **Doblaje y estudio de voz** | Doblaje multilingüe, localización internacional, narración profesional, clonación de voz con consentimiento y cambio de voz en videos. | `/clonar-minha-voz`, `/lancar-fora`, `/narrar`, `/poliglota`, `/trocar-voz` |
| `animar-imagem` | **Animar cualquier imagen** | Aporta movimiento cinematográfico natural a cualquier fotografía estática, arte publicitario, logotipo o ilustración. | `/brilho-no-logo`, `/cinemagraph`, `/empurrao-lento`, `/foto-viva`, `/parallax`, `/vapor-e-gotas`, `/voo-de-drone` |
| `video-cinematografico` | **Video cinematográfico multi-plano** | Secuencias B-roll, aperturas, tráilers y cortometrajes de varios planos con continuidad visual guiada por storyboard. | `/abertura`, `/b-roll`, `/curta`, `/drone`, `/fundo-de-site`, `/timelapse`, `/trailer` |
| `novelinha-com-personagens` | **Miniserie con personajes 3D** | Series cortas episódicas donde tus productos u objetos cobran vida como expresivos personajes 3D con diálogos llenos de humor. | `/novela-heroi`, `/novela-romance`, `/novela-traicao`, `/novela-vilao` |
| `editar-video` | **Editar y reestilizar video** | Cambia objetos, ropa, productos, personas o estilo visual dentro de un video existente, o extiende la duración de la toma. | `/desenho`, `/estender`, `/massinha`, `/quadrinho`, `/trocar`, `/trocar-pessoa`, `/trocar-produto`, `/video-anime` |

## 7. Redes Sociales y Contenido (`social`)

| Slug | Receta | Qué entrega | Comandos slash |
|---|---|---|---|
| `post-de-marca` | **Post orgánico del día** | Publicación diaria para feed en 4K con dirección de arte limpia, alto impacto visual y copy lista (novedad, aviso, tip, caso, fecha o backstage). | `/post-novidade`, `/post-aviso`, `/post-resultado`, `/post-dica`, `/post-meme`, `/post-data`, `/post-bastidor`, `/post-pergunta` |
| `carrossel-instagram` | **Carrusel de Instagram** | Secuencia completa de carrusel con portada magnética, láminas coherentes con texto legible y descripción lista para publicar. | `/capa`, `/carrossel-lancamento`, `/case`, `/comparativo`, `/dicas`, `/erros`, `/historia`, `/mito-verdade`, `/passo-a-passo`, `/perguntas`, `/processo`, `/so-fundos` |
| `thumbnail-youtube` | **Miniatura de YouTube** | Miniaturas 16:9 en 4K de alto CTR con expresión facial, fuerte contraste, título corto, portadas de Shorts y banners de canal. | `/16-conceitos`, `/banner-canal`, `/capa-shorts`, `/emocoes`, `/thumb`, `/trocar-texto` |
| `calendario-de-conteudo` | **Calendario de contenido** | Plan editorial semanal o mensual con temáticas estratégicas, formatos variados y piezas visuales ya generadas. | `/30-ideias`, `/data-comemorativa`, `/mes`, `/semana-pronta` |

## 8. Tendencias y Efectos Virales (`trends`)

| Slug | Receta | Qué entrega | Comandos slash |
|---|---|---|---|
| `efeitos-virais` | **Efectos virales en video** | Convierte un retrato en video con efectos virales listos: derretirse, estatua gigante, clones, bullet time, zoom a la Tierra y pintura viva. | `/derreter`, `/pintura-viva`, `/estatua-gigante`, `/clones`, `/bullet-time`, `/zoom-da-terra`, `/anime-transformacao`, `/blocos-de-montar`, `/encolher`, `/gigante`, `/mini-eu`, `/sumir`, `/tempo-parado`, `/virar-brinquedo`, `/virar-desenho` |
| `efeitos-de-produto` | **Efectos VFX de producto** | Comerciales impactantes en un comando: producto gigante en la ciudad, envoltura líquida, explosión de ingredientes, estudio 360 y levitación. | `/gigante-na-cidade`, `/liquid-wrap`, `/explosao-de-ingredientes`, `/splash`, `/comercial-retro`, `/360-estudio`, `/desmontagem`, `/fabrica-do-produto`, `/levitacao`, `/unboxing-magico`, `/vitrine-de-luxo` |
| `danca-da-trend` | **Baile de tendencia** | Hace que la persona, mascota o personaje de una foto replique la coreografía o gestos de un video de tendencia mediante KAIROCLONE. | *(activación directa o por slug `danca-da-trend`)* |
| `bonequinho-colecionavel` | **Figura coleccionable en caja** | Transforma a una persona, mascota o producto en figura de acción en blíster, muñeco de vinilo o miniatura coleccionable en 4K. | `/boneco-de-vinil`, `/bonequinho-na-caixa`, `/bonequinho-vivo`, `/miniatura`, `/produto-miniatura` |
| `asmr-de-produto` | **Videos ASMR de producto** | Videos ASMR satisfactorios de tu producto recreado en cristal, chocolate o gelatina siendo cortado o prensado con sonido sincronizado. | `/asmr-chocolate`, `/asmr-corte`, `/asmr-prensa`, `/asmr-vidro` |
| `estilos-artisticos` | **Estilos artísticos y décadas** | Transforma fotos y selfies en animación 3D, anime clásico, plastilina, tejido, portada de revista, cómic o estética de otras décadas. | `/anime`, `/anos-60`, `/anos-70`, `/anos-80`, `/anos-90`, `/capa-de-revista`, `/caricatura`, `/claymation`, `/dentro-da-pintura`, `/desenho-3d`, `/trico` |
| `cena-impossivel` | **Escenas imposibles y fantasía** | Coloca a una persona (sola o con su mascota) en escenas épicas conservando su identidad: astronauta, paracaidismo, dinosaurio o viaje en el tiempo. | `/astronauta`, `/beira-do-predio`, `/cena-de-acao`, `/montado-num-dinossauro`, `/outra-profissao`, `/paraquedas`, `/viagem-no-tempo` |
