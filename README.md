ï»¿# Remotion Skills

Biblioteca de referêÂªncia e recursos educacionais para **Remotion** - um framework JavaScript/React para criar vêÂ­deos programaticamente.

## Sobre

Este repositêÂ³rio contêÂ©m:

- **28 guias de boas prêÂ¡ticas** para desenvolvimento com Remotion
- **3 exemplos de animaêÂ§êÂµes** funcionais (BarChart, Typewriter, WordHighlight)
- **PromoVideo** - Sistema para criar vêÂ­deos promocionais a partir de URLs de sites

## InstalaêÂ§êÂ£o

### OpêÂ§êÂ£o 1: Instalar como Skill do Claude Code

Copie a pasta `skills/remotion` para o diretêÂ³rio `.claude/skills/` do seu projeto:

```bash
# No seu projeto
mkdir -p .claude/skills

# Clonar e copiar a skill
git clone git@github.com:linnoff88-dev/remotion-skills.git /tmp/remotion-skills
cp -r /tmp/remotion-skills/skills/remotion .claude/skills/

# Estrutura final
# .claude/skills/remotion/
# ê¢âÅê¢ââ¬ê¢ââ¬ SKILL.md
# ê¢ââê¢ââ¬ê¢ââ¬ rules/
#     ê¢âÅê¢ââ¬ê¢ââ¬ animations.md
#     ê¢âÅê¢ââ¬ê¢ââ¬ compositions.md
#     ê¢ââê¢ââ¬ê¢ââ¬ ... (28 guias)
```

**Windows (PowerShell):**
```powershell
# Criar diretêÂ³rio
New-Item -ItemType Directory -Force -Path .claude\skills

# Clonar e copiar
git clone git@github.com:linnoff88-dev/remotion-skills.git $env:TEMP\remotion-skills
Copy-Item -Recurse $env:TEMP\remotion-skills\skills\remotion .claude\skills\
```

O Claude Code reconhecerêÂ¡ automaticamente a skill e usarêÂ¡ as boas prêÂ¡ticas ao trabalhar com Remotion.

### OpêÂ§êÂ£o 2: Clonar o RepositêÂ³rio Completo

```bash
# Clonar o repositêÂ³rio
git clone git@github.com:linnoff88-dev/remotion-skills.git
cd remotion-skills

# Instalar dependêÂªncias
npm install

# Iniciar o Remotion Studio
npm run dev
```

### OpêÂ§êÂ£o 3: One-liner (Unix/Mac)

```bash
mkdir -p .claude/skills && curl -sL https://github.com/linnoff88-dev/remotion-skills/archive/main.tar.gz | tar -xz --strip-components=2 -C .claude/skills remotion-skills-main/skills/remotion
```

## Tech Stack

| Tecnologia | VersêÂ£o | Uso |
|------------|--------|-----|
| Remotion | 4.0.0 | Framework de vêÂ­deo |
| React | 18+ | Componentes UI |
| TypeScript | - | Tipagem |
| Three.js | - | Suporte 3D |
| Lottie | - | AnimaêÂ§êÂµes |
| Google Fonts | - | Fontes |

## Estrutura do Projeto

```
remotion-skills/
ê¢âÅê¢ââ¬ê¢ââ¬ src/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ index.ts                    # Ponto de entrada
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ Root.tsx                    # ComposiêÂ§êÂµes Remotion
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ PromoVideo/                 # Sistema de vêÂ­deos promocionais
ê¢ââ       ê¢âÅê¢ââ¬ê¢ââ¬ types.ts                # Tipos TypeScript
ê¢ââ       ê¢âÅê¢ââ¬ê¢ââ¬ capture-site.ts         # InstruêÂ§êÂµes para Agent Browser
ê¢ââ       ê¢âÅê¢ââ¬ê¢ââ¬ PromoVideo.tsx          # ComposiêÂ§êÂ£o principal
ê¢ââ       ê¢âÅê¢ââ¬ê¢ââ¬ index.ts
ê¢ââ       ê¢ââê¢ââ¬ê¢ââ¬ components/
ê¢ââ           ê¢âÅê¢ââ¬ê¢ââ¬ IntroScene.tsx      # Cena de abertura
ê¢ââ           ê¢âÅê¢ââ¬ê¢ââ¬ StatsScene.tsx      # EstatêÂ­sticas animadas
ê¢ââ           ê¢âÅê¢ââ¬ê¢ââ¬ FeaturesScene.tsx   # Lista de features
ê¢ââ           ê¢âÅê¢ââ¬ê¢ââ¬ CTAScene.tsx        # Call to action
ê¢ââ           ê¢âÅê¢ââ¬ê¢ââ¬ Transition.tsx      # TransiêÂ§êÂµes entre cenas
ê¢ââ           ê¢ââê¢ââ¬ê¢ââ¬ index.ts
ê¢ââ
ê¢âÅê¢ââ¬ê¢ââ¬ skills/remotion/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ SKILL.md                    # êÂndice de documentaêÂ§êÂ£o
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ rules/                      # 28 guias de boas prêÂ¡ticas
ê¢ââ       ê¢âÅê¢ââ¬ê¢ââ¬ assets/                 # Exemplos de cêÂ³digo
ê¢ââ       ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ charts-bar-chart.tsx
ê¢ââ       ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ text-animations-typewriter.tsx
ê¢ââ       ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ text-animations-word-highlight.tsx
ê¢ââ       ê¢âÅê¢ââ¬ê¢ââ¬ animations.md
ê¢ââ       ê¢âÅê¢ââ¬ê¢ââ¬ compositions.md
ê¢ââ       ê¢âÅê¢ââ¬ê¢ââ¬ timing.md
ê¢ââ       ê¢ââê¢ââ¬ê¢ââ¬ ... (25 mais guias)
ê¢ââ
ê¢âÅê¢ââ¬ê¢ââ¬ package.json
ê¢âÅê¢ââ¬ê¢ââ¬ tsconfig.json
ê¢ââê¢ââ¬ê¢ââ¬ README.md
```

## ComposiêÂ§êÂµes DisponêÂ­veis

### Promo Videos

| ID | DescriêÂ§êÂ£o | DuraêÂ§êÂ£o | ResoluêÂ§êÂ£o |
|----|-----------|---------|-----------|
| `PromoVideo` | VêÂ­deo promocional com dados de exemplo | 10s | 1920x1080 |
| `PromoVideoCustom` | VêÂ­deo promocional customizêÂ¡vel | 10s | 1920x1080 |

### Examples

| ID | DescriêÂ§êÂ£o | DuraêÂ§êÂ£o | ResoluêÂ§êÂ£o |
|----|-----------|---------|-----------|
| `BarChart` | GrêÂ¡fico de barras animado | 4s | 1280x720 |
| `Typewriter` | Efeito mêÂ¡quina de escrever | 6s | 1920x1080 |
| `WordHighlight` | Destaque de palavras | 3s | 1080x1080 |

## Guias de Boas PrêÂ¡ticas

### Conceitos Fundamentais

| Guia | DescriêÂ§êÂ£o |
|------|-----------|
| [animations.md](skills/remotion/rules/animations.md) | Fundamentos de animaêÂ§êÂ£o baseada em frames |
| [compositions.md](skills/remotion/rules/compositions.md) | DefiniêÂ§êÂ£o de composiêÂ§êÂµes, pastas, stills |
| [timing.md](skills/remotion/rules/timing.md) | InterpolaêÂ§êÂ£o, easing, animaêÂ§êÂµes spring |
| [sequencing.md](skills/remotion/rules/sequencing.md) | PadrêÂµes de sequenciamento |

### MêÂ­dia e Assets

| Guia | DescriêÂ§êÂ£o |
|------|-----------|
| [assets.md](skills/remotion/rules/assets.md) | ImportaêÂ§êÂ£o de imagens, vêÂ­deos, êÂ¡udio, fontes |
| [images.md](skills/remotion/rules/images.md) | Embedding de imagens |
| [videos.md](skills/remotion/rules/videos.md) | Playback de vêÂ­deo, trimming, volume, velocidade |
| [audio.md](skills/remotion/rules/audio.md) | ManipulaêÂ§êÂ£o de êÂ¡udio |
| [fonts.md](skills/remotion/rules/fonts.md) | Google Fonts e fontes locais |

### ConteêÂºdo Visual

| Guia | DescriêÂ§êÂ£o |
|------|-----------|
| [3d.md](skills/remotion/rules/3d.md) | Three.js e React Three Fiber |
| [charts.md](skills/remotion/rules/charts.md) | VisualizaêÂ§êÂ£o de dados e grêÂ¡ficos |
| [gifs.md](skills/remotion/rules/gifs.md) | SincronizaêÂ§êÂ£o de GIFs |
| [lottie.md](skills/remotion/rules/lottie.md) | AnimaêÂ§êÂµes Lottie |
| [tailwind.md](skills/remotion/rules/tailwind.md) | IntegraêÂ§êÂ£o com TailwindCSS |

### Texto e Legendas

| Guia | DescriêÂ§êÂ£o |
|------|-----------|
| [text-animations.md](skills/remotion/rules/text-animations.md) | AnimaêÂ§êÂµes de texto (typewriter, highlight) |
| [display-captions.md](skills/remotion/rules/display-captions.md) | ExibiêÂ§êÂ£o de legendas estilo TikTok |
| [import-srt-captions.md](skills/remotion/rules/import-srt-captions.md) | ImportaêÂ§êÂ£o de arquivos .srt |
| [transcribe-captions.md](skills/remotion/rules/transcribe-captions.md) | TranscriêÂ§êÂ£o de êÂ¡udio para legendas |
| [measuring-text.md](skills/remotion/rules/measuring-text.md) | MediêÂ§êÂ£o de dimensêÂµes de texto |

### TêÂ³picos AvanêÂ§ados

| Guia | DescriêÂ§êÂ£o |
|------|-----------|
| [transitions.md](skills/remotion/rules/transitions.md) | TransiêÂ§êÂµes entre cenas |
| [trimming.md](skills/remotion/rules/trimming.md) | TêÂ©cnicas de trimming |
| [measuring-dom-nodes.md](skills/remotion/rules/measuring-dom-nodes.md) | MediêÂ§êÂ£o de elementos DOM |
| [calculate-metadata.md](skills/remotion/rules/calculate-metadata.md) | Metadados dinêÂ¢micos |
| [extract-frames.md](skills/remotion/rules/extract-frames.md) | ExtraêÂ§êÂ£o de frames de vêÂ­deos |
| [can-decode.md](skills/remotion/rules/can-decode.md) | DetecêÂ§êÂ£o de codec de vêÂ­deo |
| [get-video-duration.md](skills/remotion/rules/get-video-duration.md) | Obter duraêÂ§êÂ£o de vêÂ­deo |
| [get-video-dimensions.md](skills/remotion/rules/get-video-dimensions.md) | Obter dimensêÂµes de vêÂ­deo |
| [get-audio-duration.md](skills/remotion/rules/get-audio-duration.md) | Obter duraêÂ§êÂ£o de êÂ¡udio |

## PromoVideo - VêÂ­deos Promocionais

Sistema para criar vêÂ­deos promocionais automaticamente a partir de dados de um site.

### Estrutura do VêÂ­deo

O vêÂ­deo tem 10 segundos (300 frames a 30fps) dividido em:

1. **Intro (0-3s)** - TêÂ­tulo, descriêÂ§êÂ£o e screenshot do site
2. **Stats (3-5.5s)** - EstatêÂ­sticas animadas (usuêÂ¡rios, paêÂ­ses, etc.)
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

1. ForneêÂ§a uma URL de site
2. O Agent Browser captura screenshots e analisa cores
3. Dados sêÂ£o extraêÂ­dos (têÂ­tulo, stats, features)
4. O vêÂ­deo êÂ© gerado automaticamente
5. Agent Browser pode assistir e dar feedback para melhorias

## Comandos

```bash
# Desenvolvimento
npm run dev              # Inicia Remotion Studio

# RenderizaêÂ§êÂ£o
npx remotion render PromoVideo out/promo.mp4
npx remotion render BarChart out/chart.mp4
npx remotion render Typewriter out/typewriter.mp4
```

## Regras Importantes do Remotion

| Fazer | NêÂ£o Fazer |
|-------|-----------|
| Usar `useCurrentFrame()` | CSS animations/transitions |
| Usar `interpolate()` ou `spring()` | `setTimeout` ou `setInterval` |
| Assets via `staticFile()` | URLs externas sem tratamento |
| Tipo `type` para props | `interface` para props de composiêÂ§êÂ£o |

### Exemplo BêÂ¡sico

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

## DependêÂªncias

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

## Links êÅ¡teis

- [Remotion Documentation](https://www.remotion.dev/docs)
- [Remotion GitHub](https://github.com/remotion-dev/remotion)
- [React Three Fiber](https://docs.pmnd.rs/react-three-fiber)

## LicenêÂ§a

Este projeto êÂ© baseado no template oficial do Remotion.

---

Criado com Remotion e Claude Code

---

Projeto  - ARCKHÉe