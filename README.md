# Remotion Skills

Biblioteca de referÃªncia e recursos educacionais para **Remotion** - um framework JavaScript/React para criar vÃ­deos programaticamente.

## Sobre

Este repositÃ³rio contÃ©m:

- **28 guias de boas prÃ¡ticas** para desenvolvimento com Remotion
- **3 exemplos de animaÃ§Ãµes** funcionais (BarChart, Typewriter, WordHighlight)
- **PromoVideo** - Sistema para criar vÃ­deos promocionais a partir de URLs de sites

## InstalaÃ§Ã£o

### OpÃ§Ã£o 1: Instalar como Skill do Claude Code

Copie a pasta `skills/remotion` para o diretÃ³rio `.claude/skills/` do seu projeto:

```bash
# No seu projeto
mkdir -p .claude/skills

# Clonar e copiar a skill
git clone git@github.com:inematds/remotion-skills.git /tmp/remotion-skills
cp -r /tmp/remotion-skills/skills/remotion .claude/skills/

# Estrutura final
# .claude/skills/remotion/
# â”œâ”€â”€ SKILL.md
# â””â”€â”€ rules/
#     â”œâ”€â”€ animations.md
#     â”œâ”€â”€ compositions.md
#     â””â”€â”€ ... (28 guias)
```

**Windows (PowerShell):**
```powershell
# Criar diretÃ³rio
New-Item -ItemType Directory -Force -Path .claude\skills

# Clonar e copiar
git clone git@github.com:inematds/remotion-skills.git $env:TEMP\remotion-skills
Copy-Item -Recurse $env:TEMP\remotion-skills\skills\remotion .claude\skills\
```

O Claude Code reconhecerÃ¡ automaticamente a skill e usarÃ¡ as boas prÃ¡ticas ao trabalhar com Remotion.

### OpÃ§Ã£o 2: Clonar o RepositÃ³rio Completo

```bash
# Clonar o repositÃ³rio
git clone git@github.com:inematds/remotion-skills.git
cd remotion-skills

# Instalar dependÃªncias
npm install

# Iniciar o Remotion Studio
npm run dev
```

### OpÃ§Ã£o 3: One-liner (Unix/Mac)

```bash
mkdir -p .claude/skills && curl -sL https://github.com/inematds/remotion-skills/archive/main.tar.gz | tar -xz --strip-components=2 -C .claude/skills remotion-skills-main/skills/remotion
```

## Tech Stack

| Tecnologia | VersÃ£o | Uso |
|------------|--------|-----|
| Remotion | 4.0.0 | Framework de vÃ­deo |
| React | 18+ | Componentes UI |
| TypeScript | - | Tipagem |
| Three.js | - | Suporte 3D |
| Lottie | - | AnimaÃ§Ãµes |
| Google Fonts | - | Fontes |

## Estrutura do Projeto

```
remotion-skills/
â”œâ”€â”€ src/
â”‚   â”œâ”€â”€ index.ts                    # Ponto de entrada
â”‚   â”œâ”€â”€ Root.tsx                    # ComposiÃ§Ãµes Remotion
â”‚   â””â”€â”€ PromoVideo/                 # Sistema de vÃ­deos promocionais
â”‚       â”œâ”€â”€ types.ts                # Tipos TypeScript
â”‚       â”œâ”€â”€ capture-site.ts         # InstruÃ§Ãµes para Agent Browser
â”‚       â”œâ”€â”€ PromoVideo.tsx          # ComposiÃ§Ã£o principal
â”‚       â”œâ”€â”€ index.ts
â”‚       â””â”€â”€ components/
â”‚           â”œâ”€â”€ IntroScene.tsx      # Cena de abertura
â”‚           â”œâ”€â”€ StatsScene.tsx      # EstatÃ­sticas animadas
â”‚           â”œâ”€â”€ FeaturesScene.tsx   # Lista de features
â”‚           â”œâ”€â”€ CTAScene.tsx        # Call to action
â”‚           â”œâ”€â”€ Transition.tsx      # TransiÃ§Ãµes entre cenas
â”‚           â””â”€â”€ index.ts
â”‚
â”œâ”€â”€ skills/remotion/
â”‚   â”œâ”€â”€ SKILL.md                    # Ãndice de documentaÃ§Ã£o
â”‚   â””â”€â”€ rules/                      # 28 guias de boas prÃ¡ticas
â”‚       â”œâ”€â”€ assets/                 # Exemplos de cÃ³digo
â”‚       â”‚   â”œâ”€â”€ charts-bar-chart.tsx
â”‚       â”‚   â”œâ”€â”€ text-animations-typewriter.tsx
â”‚       â”‚   â””â”€â”€ text-animations-word-highlight.tsx
â”‚       â”œâ”€â”€ animations.md
â”‚       â”œâ”€â”€ compositions.md
â”‚       â”œâ”€â”€ timing.md
â”‚       â””â”€â”€ ... (25 mais guias)
â”‚
â”œâ”€â”€ package.json
â”œâ”€â”€ tsconfig.json
â””â”€â”€ README.md
```

## ComposiÃ§Ãµes DisponÃ­veis

### Promo Videos

| ID | DescriÃ§Ã£o | DuraÃ§Ã£o | ResoluÃ§Ã£o |
|----|-----------|---------|-----------|
| `PromoVideo` | VÃ­deo promocional com dados de exemplo | 10s | 1920x1080 |
| `PromoVideoCustom` | VÃ­deo promocional customizÃ¡vel | 10s | 1920x1080 |

### Examples

| ID | DescriÃ§Ã£o | DuraÃ§Ã£o | ResoluÃ§Ã£o |
|----|-----------|---------|-----------|
| `BarChart` | GrÃ¡fico de barras animado | 4s | 1280x720 |
| `Typewriter` | Efeito mÃ¡quina de escrever | 6s | 1920x1080 |
| `WordHighlight` | Destaque de palavras | 3s | 1080x1080 |

## Guias de Boas PrÃ¡ticas

### Conceitos Fundamentais

| Guia | DescriÃ§Ã£o |
|------|-----------|
| [animations.md](skills/remotion/rules/animations.md) | Fundamentos de animaÃ§Ã£o baseada em frames |
| [compositions.md](skills/remotion/rules/compositions.md) | DefiniÃ§Ã£o de composiÃ§Ãµes, pastas, stills |
| [timing.md](skills/remotion/rules/timing.md) | InterpolaÃ§Ã£o, easing, animaÃ§Ãµes spring |
| [sequencing.md](skills/remotion/rules/sequencing.md) | PadrÃµes de sequenciamento |

### MÃ­dia e Assets

| Guia | DescriÃ§Ã£o |
|------|-----------|
| [assets.md](skills/remotion/rules/assets.md) | ImportaÃ§Ã£o de imagens, vÃ­deos, Ã¡udio, fontes |
| [images.md](skills/remotion/rules/images.md) | Embedding de imagens |
| [videos.md](skills/remotion/rules/videos.md) | Playback de vÃ­deo, trimming, volume, velocidade |
| [audio.md](skills/remotion/rules/audio.md) | ManipulaÃ§Ã£o de Ã¡udio |
| [fonts.md](skills/remotion/rules/fonts.md) | Google Fonts e fontes locais |

### ConteÃºdo Visual

| Guia | DescriÃ§Ã£o |
|------|-----------|
| [3d.md](skills/remotion/rules/3d.md) | Three.js e React Three Fiber |
| [charts.md](skills/remotion/rules/charts.md) | VisualizaÃ§Ã£o de dados e grÃ¡ficos |
| [gifs.md](skills/remotion/rules/gifs.md) | SincronizaÃ§Ã£o de GIFs |
| [lottie.md](skills/remotion/rules/lottie.md) | AnimaÃ§Ãµes Lottie |
| [tailwind.md](skills/remotion/rules/tailwind.md) | IntegraÃ§Ã£o com TailwindCSS |

### Texto e Legendas

| Guia | DescriÃ§Ã£o |
|------|-----------|
| [text-animations.md](skills/remotion/rules/text-animations.md) | AnimaÃ§Ãµes de texto (typewriter, highlight) |
| [display-captions.md](skills/remotion/rules/display-captions.md) | ExibiÃ§Ã£o de legendas estilo TikTok |
| [import-srt-captions.md](skills/remotion/rules/import-srt-captions.md) | ImportaÃ§Ã£o de arquivos .srt |
| [transcribe-captions.md](skills/remotion/rules/transcribe-captions.md) | TranscriÃ§Ã£o de Ã¡udio para legendas |
| [measuring-text.md](skills/remotion/rules/measuring-text.md) | MediÃ§Ã£o de dimensÃµes de texto |

### TÃ³picos AvanÃ§ados

| Guia | DescriÃ§Ã£o |
|------|-----------|
| [transitions.md](skills/remotion/rules/transitions.md) | TransiÃ§Ãµes entre cenas |
| [trimming.md](skills/remotion/rules/trimming.md) | TÃ©cnicas de trimming |
| [measuring-dom-nodes.md](skills/remotion/rules/measuring-dom-nodes.md) | MediÃ§Ã£o de elementos DOM |
| [calculate-metadata.md](skills/remotion/rules/calculate-metadata.md) | Metadados dinÃ¢micos |
| [extract-frames.md](skills/remotion/rules/extract-frames.md) | ExtraÃ§Ã£o de frames de vÃ­deos |
| [can-decode.md](skills/remotion/rules/can-decode.md) | DetecÃ§Ã£o de codec de vÃ­deo |
| [get-video-duration.md](skills/remotion/rules/get-video-duration.md) | Obter duraÃ§Ã£o de vÃ­deo |
| [get-video-dimensions.md](skills/remotion/rules/get-video-dimensions.md) | Obter dimensÃµes de vÃ­deo |
| [get-audio-duration.md](skills/remotion/rules/get-audio-duration.md) | Obter duraÃ§Ã£o de Ã¡udio |

## PromoVideo - VÃ­deos Promocionais

Sistema para criar vÃ­deos promocionais automaticamente a partir de dados de um site.

### Estrutura do VÃ­deo

O vÃ­deo tem 10 segundos (300 frames a 30fps) dividido em:

1. **Intro (0-3s)** - TÃ­tulo, descriÃ§Ã£o e screenshot do site
2. **Stats (3-5.5s)** - EstatÃ­sticas animadas (usuÃ¡rios, paÃ­ses, etc.)
3. **Features (5.5-8s)** - Lista de features com checkmarks
4. **CTA (8-10s)** - Call to action final

### Tipos de Dados

```typescript
interface SiteData {
  url: string;
  title: string;
  description: string;
  stats: { label: string; value: string }[];
  colors: {
    primary: string;
    secondary: string;
    accent: string;
    background: string;
    text: string;
  };
  screenshots: string[];
  features: string[];
  cta: { text: string; url: string };
}
```

### Uso com Claude Code + Agent Browser

1. ForneÃ§a uma URL de site
2. O Agent Browser captura screenshots e analisa cores
3. Dados sÃ£o extraÃ­dos (tÃ­tulo, stats, features)
4. O vÃ­deo Ã© gerado automaticamente
5. Agent Browser pode assistir e dar feedback para melhorias

## Comandos

```bash
# Desenvolvimento
npm run dev              # Inicia Remotion Studio

# RenderizaÃ§Ã£o
npx remotion render PromoVideo out/promo.mp4
npx remotion render BarChart out/chart.mp4
npx remotion render Typewriter out/typewriter.mp4
```

## Regras Importantes do Remotion

| Fazer | NÃ£o Fazer |
|-------|-----------|
| Usar `useCurrentFrame()` | CSS animations/transitions |
| Usar `interpolate()` ou `spring()` | `setTimeout` ou `setInterval` |
| Assets via `staticFile()` | URLs externas sem tratamento |
| Tipo `type` para props | `interface` para props de composiÃ§Ã£o |

### Exemplo BÃ¡sico

```tsx
import { AbsoluteFill, useCurrentFrame, interpolate } from 'remotion';

export const MyAnimation = () => {
  const frame = useCurrentFrame();

  const opacity = interpolate(frame, [0, 30], [0, 1]);

  return (
    <AbsoluteFill style={{ opacity }}>
      <h1>Hello Remotion!</h1>
    </AbsoluteFill>
  );
};
```

## DependÃªncias

```json
{
  "remotion": "^4.0.0",
  "@remotion/cli": "^4.0.0",
  "@remotion/bundler": "^4.0.0",
  "@remotion/shapes": "^4.0.0",
  "@remotion/three": "^4.0.0",
  "@remotion/lottie": "^4.0.0",
  "@remotion/google-fonts": "^4.0.0",
  "react": "^18.0.0",
  "react-dom": "^18.0.0"
}
```

## Links Ãšteis

- [Remotion Documentation](https://www.remotion.dev/docs)
- [Remotion GitHub](https://github.com/remotion-dev/remotion)
- [React Three Fiber](https://docs.pmnd.rs/react-three-fiber)

## LicenÃ§a

Este projeto Ã© baseado no template oficial do Remotion.

---

Criado com Remotion e Claude Code

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe