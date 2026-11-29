---
title: Solução de problemas
layout: steps
---

Procure abaixo o que você está vendo. Quando algo dá errado, o CoreFX normalmente avisa sozinho: um aviso laranja na tela, ou uma linha no menu dele. Essas mensagens aparecem em inglês, e nesta página elas estão citadas palavra por palavra para você encontrar.

Ainda travado? Pergunte no nosso [Discord](https://discord.gg/jK4SRmBqYt) e leve o que a seção **Pedindo ajuda**, no fim, lista.

## Confira isto primeiro {open}

1. **Shader Quality** e **Post FX** estão no máximo nas configurações gráficas do jogo (no Legacy, Shader Quality em High ou Very High, e Stereo 3D desligado). Em configurações mais baixas o jogo usa shaders que o CoreFX não substitui.
2. Só o ReShade do CoreFX está instalado. Remova qualquer outro arquivo de ReShade ou ENBSeries: `d3d11.dll`, `d3d12.dll`, `dxgi.dll`, `dxgi.asi`, `ReShade.asi` que não vieram com o CoreFX.
3. O seu CoreFX é o feito para a sua versão do jogo. Uma atualização do jogo pode mudar os shaders dele, e aí o CoreFX precisa da própria atualização.
4. Nenhum outro mod gráfico, de clima ou de upscaling está instalado junto com o CoreFX.
5. O seu driver de vídeo está atualizado.

## Page Up não faz nada / o overlay do ReShade não aparece

- Quando o jogo abre, o ReShade mostra um pequeno banner no topo da tela. Sem banner, o ReShade não carregou: confira se o arquivo dele está ao lado do `GTA5.exe` (no FiveM, na pasta `plugins` como `dxgi.dll`).
- **Legacy Singleplayer:** renomeie o `d3d12.dll` na pasta do jogo para `dxgi.dll` e abra o jogo de novo.
- Outra ferramenta pode estar usando o Page Up. As configurações do próprio overlay do ReShade deixam você trocar a tecla.

## O jogo parece o original, ou está errado

- **"CoreFX: shaders not running"**: normal no menu principal e nas telas de carregamento. Se continuar enquanto você joga, confira as configurações gráficas de **Confira isto primeiro** e reinicie o jogo. Se isso estiver certo, o mais provável é que uma atualização do jogo tenha mudado os shaders dele: atualize o CoreFX.
- **"CoreFX: its weather files are not loaded"**: os climas do jogo não são os do CoreFX, então o céu, as nuvens, a luz e as cores ficam errados. No singleplayer, instale o CoreFX de novo depois de qualquer outro mod que mude os arquivos de clima. No FiveM os climas vêm do servidor: um servidor sem o recurso do CoreFX, ou com outro recurso de clima, mostra isso.
- **"CoreFX: this weather is not CoreFX's"**: os climas do CoreFX estão carregados, mas outro mod ou recurso do FiveM substitui alguns deles, e este é um. Pode ficar errado até o clima mudar.
- **"CoreFX: can't read the game's camera"** (Legacy): outro mod muda como o jogo renderiza, quase sempre outro mod de upscaling. TAA, DLSS, FSR, XeSS, FXRT, as nuvens, a fumaça e o motion blur ficam desligados até você removê-lo e reiniciar.
- Noites muito escuras em alguns climas: as mesmas configurações gráficas resolvem, e o CoreFX é ajustado para o brilho do jogo em torno de 40-50 %.

## A imagem está borrada ou suave

- **Legacy:** desligue o MSAA, o TXAA e o FXAA do jogo e deixe o Anti-Aliasing do CoreFX fazer o trabalho. MSAA por cima de TAA, DLSS, FSR ou XeSS deixa a imagem inteira borrada em alguns PCs; o CoreFX mostra um aviso curto quando vê os dois juntos.
- Aumente o **Sharpness** embaixo do Anti-Aliasing, ou tente outro **Preset** do DLSS.
- Se o Frame Scaling do jogo estiver abaixo de 1.000, a imagem está passando por upscaling. A nitidez das texturas para um Frame Scaling novo só vale depois de reiniciar.
- Não gosta de motion blur? Camera > Motion Blur no menu (no Enhanced, Motion Blur Strength em 0 ou a configuração do próprio jogo).

## Taxa de quadros baixa, ou ela cai e fica baixa

- Cada configuração do menu mostra o custo: Free, Low, Medium, High, Extreme, ou Saves para as que deixam o jogo mais rápido. Comece pelas High e Extreme: Ray Tracing (FXRT, FXPT), Volumetric Clouds e Volumetric Smoke.
- Ligue o **Performance Mode** na aba Ray Tracing e o **Performance Mode** em Sky > Volumetric Clouds.
- **Options > Video Memory** mostra quanta memória de vídeo o jogo está usando. Se disser que o jogo passou do orçamento, a taxa de quadros sofre até liberar memória: baixe as configurações de textura ou desligue recursos.
- **Legacy:** deixe o **Fit Texture Budget to VRAM** ligado (o padrão). Ele impede que as texturas do jogo e o CoreFX juntos transbordem a placa, que é o que faz a taxa de quadros cair e nunca se recuperar. Numa placa de 4 GB isso quer dizer que o controle Extended Texture Budget do FiveM não tem efeito.
- O **Low Latency** custa quadros neste jogo: cerca de um sexto a menos em troca de cerca de um terço a menos de lag. Deixe desligado se a taxa de quadros importa mais.
- No Legacy, DLSS, FSR ou XeSS com Frame Scaling abaixo de 1.000 renderizam menor e normalmente aumentam a taxa de quadros. A geração de quadros funciona melhor a partir de uns 60 fps.

## DLSS, FSR ou XeSS não inicia (Legacy)

A linha **Running now** embaixo do Anti-Aliasing diz o que realmente desenhou o último quadro. Se o método que você escolheu não puder rodar, ela diz o motivo e o TAA assume.
- **DLSS** precisa de uma placa NVIDIA RTX e de um driver recente.
- **FSR** precisa do Windows 11 e de uma placa com Direct3D 12.
- **XeSS** precisa do mesmo, mais o [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) 14.40 ou mais novo (x64).
- Mantenha a pasta `CoreFX\Libraries` que o pacote instala: os arquivos do DLSS, do FSR e do XeSS ficam lá.

## A geração de quadros não inicia (Legacy)

- Coloque o **Screen Type** do jogo em **Windowed Borderless**. Tela cheia exclusiva não funciona com ela.
- Se o menu disser que a swap chain **could not be made**, desligue as **Otimizações para jogos em janela** do Windows 11 (Configurações do Windows > Sistema > Tela > Gráficos > Configurações gráficas avançadas, ou só para o GTA5.exe na lista de apps de lá) e reinicie o jogo.
- A geração de quadros do **NVIDIA DLSS** precisa de uma placa da série RTX 40 ou mais nova e de um driver recente. AMD FSR e Intel XeSS rodam em qualquer placa recente.
- A geração de quadros do **Intel XeSS** não funciona enquanto o RivaTuner Statistics Server (RTSS, que também faz parte do MSI Afterburner) está rodando: o overlay dele faz o jogo fechar por causa dela. Feche o RTSS, ou use a geração de quadros do AMD FSR, que funciona com ele.
- Ela pausa enquanto o menu está aberto, e precisa do ReShade que vem com o CoreFX (veja o próximo item).

## "CoreFX: this is not CoreFX's ReShade"

O CoreFX está rodando dentro de um ReShade que não veio com ele, normalmente um instalado à mão ou por outro mod. Algumas partes do CoreFX precisam da própria versão: os efeitos de ReShade dele não carregam e, no Legacy, a geração de quadros não funciona. Instale o CoreFX de novo, ou coloque de volta os arquivos de ReShade que ele instala, e remova o outro ReShade.

## FXRT, FXPT ou um denoiser não inicia

- **"CoreFX: FXRT could not start"** (Legacy): o aviso diz o motivo. O FXRT precisa de ray tracing por hardware (NVIDIA RTX, ou Radeon RX 6000 e mais novas) e de um driver atualizado. Enquanto isso, a iluminação do próprio jogo é usada; coloque o Ray Tracing em Vanilla para tirar o aviso.
- **"CoreFX: turn off Reflection MSAA for ray-traced Reflections"** (Legacy): os Reflections do FXRT estão ligados, e o Reflection MSAA do jogo também. Com ele ligado, os reflexos não conseguem usar o mapa de reflexos do jogo, então boa parte do que mostram fica cinza, quase preto e branco. Desligue o Reflection MSAA em Settings > Graphics do jogo: ele só suaviza o mapa de reflexos do próprio jogo, que o FXRT substitui.
- O **FXPT** (Enhanced) precisa do ray tracing ligado e de todas as opções de ray tracing das configurações gráficas do jogo no máximo. Em configurações mais baixas, partes dele rodam como as do jogo.
- O **Ray Reconstruction** precisa de uma placa RTX e do DLSS selecionado nas configurações gráficas do jogo. O **FSR Ray Regeneration** precisa de uma placa Radeon RX 9000 no Windows 11. Se algum dos dois não iniciar, o NRD faz o denoising até o jogo ser reiniciado, e o menu avisa.
- **"CoreFX: ray tracing is partly running on the game's own shaders"** (Enhanced): o FXPT está ligado, mas a sua placa de vídeo ou configuração de ray tracing do jogo usa alguns shaders dos quais o CoreFX ainda não tem versão. Essas partes rodam como as do jogo. Coloque o Ray Tracing em Vanilla para tirar o aviso.

## O HDR não liga, ou a imagem congela

- Ligue o "Use HDR" do Windows na tela em que o jogo está, coloque o **HDR Mode** em **On** na aba HDR e **reinicie o jogo**. A aba diz se o HDR está ativo nesta sessão.
- **Enhanced:** o HDR do jogo precisa estar desligado e o DLSS ligado.
- **"CoreFX: DLSS Frame Generation conflicts with HDR"** (Enhanced): com os dois ligados, a imagem para de atualizar. Instale o [DLSS fix addon](https://github.com/clshortfuse/renodx/releases/download/snapshot/renodx-dlssfix.addon64) do RenoDX ao lado do executável do jogo, ou desligue um dos dois.

## FiveM

- **"CoreFX: the Singleplayer edition does not run in FiveM"**: o addon do Legacy Singleplayer está na sua pasta `plugins` do FiveM. Lá ele fica desligado. Instale o pacote Legacy FiveM no lugar dele.
- **"ReShade Blocked"**: aperte **F8** no menu principal do FiveM e procure a linha que começa com `script:reshade Blocked load of ReShade version 5 or higher`, com um ID depois. Abra o `CitizenFX.ini` na sua pasta FiveM Application Data e adicione isto, com o seu ID no lugar de `ID:XXXXXX`:

```
[Addons]
ReShade5=ID:XXXXXX acknowledged that ReShade 5.x has a bug that will lead to game crashes
```

- Servidores com **Pure Mode** obrigatório não permitem o CoreFX.
- Versões antigas do CoreFX colocavam shaders em `FiveM.app\citizen\common\shaders\win32_40_final`. Remova-os antes de instalar esta.

## O jogo fecha (crash)

- Primeiro tire todo o resto: outros arquivos de ReShade ou ENB, outros mods gráficos ou de upscaling, mods ASI que talvez não estejam atualizados para a sua versão do jogo (o ScriptHookV e os trainers quebram depois das atualizações do jogo). Depois coloque de volta um de cada vez.
- Legacy com a geração de quadros do Intel XeSS: feche o overlay do RTSS / MSI Afterburner (veja **A geração de quadros não inicia**).
- Desligue os recursos High e Extreme para ver se algum deles é a causa, e depois ligue de volta.
- No FiveM, guarde o relatório de crash que o FiveM oferece para salvar e mande para a gente junto com os logs abaixo.

## Configurações: resetar, menu vazio, arquivos danificados

- O **Reset all** embaixo das abas do menu volta todas as configurações ao padrão. As suas configurações ficam salvas em `CoreFX\Presets\CoreFX.ini`; apagar esse arquivo faz o mesmo.
- **"CoreFX: settings not loaded - no UI settings"** ou **"CoreFX: the add-on's shader pack is missing or damaged."**: o `CoreFX.addon64` está danificado ou incompleto. Instale o CoreFX de novo a partir do pacote que você baixou com a gente.
- O **Hide on-screen warnings** (Options) silencia os avisos, mas vale a pena corrigir antes o que eles apontam.

## Pedindo ajuda

Pergunte no nosso [Discord](https://discord.gg/jK4SRmBqYt) e inclua:
- Qual jogo (Legacy ou Enhanced), qual pacote (Singleplayer ou FiveM) e a versão do CoreFX.
- A sua placa de vídeo, e se é Windows 10 ou 11.
- O `ReShade.log` da sessão que deu problema: ao lado do `GTA5.exe` no singleplayer, na pasta `plugins` do FiveM no FiveM. Ele é reescrito a cada início, então copie antes de abrir o jogo de novo.
- Um print de qualquer aviso laranja e da linha do menu que fala do problema.
- O que você já tentou desta página.
