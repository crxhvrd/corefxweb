---
title: Requisitos
layout: sections
---

Antes de instalar e usar o CoreFX, confira se o seu sistema atende a estes requisitos.

> [!WARNING] Não é recomendado misturar o CoreFX com outros mods gráficos: isso pode quebrar o jogo. Observe que o ENBSeries não tem mais suporte nem do seu desenvolvedor nem do CoreFX. Ao usar o CoreFX, você concorda automaticamente com estas regras.

## Requisitos de hardware do Legacy

- Mínimo: NVIDIA GeForce RTX 2060 Super ou AMD Radeon RX 5700
- Recomendado: NVIDIA GeForce RTX 3070 ou AMD Radeon RX 6700 XT
- FXRT (ray tracing): uma placa de vídeo com ray tracing por hardware, NVIDIA RTX ou AMD Radeon RX 6000 e mais novas, e um driver atualizado.
- DLSS: uma placa NVIDIA RTX. FSR e XeSS: Windows 11 e uma placa com Direct3D 12. DLSS Frame Generation: série RTX 40 ou mais nova.

## Requisitos de hardware do Enhanced

- Mínimo com ray tracing: NVIDIA GeForce RTX 3060 ou AMD Radeon RX 6600 XT
- Recomendado com ray tracing: NVIDIA GeForce RTX 4060 Ti ou AMD Radeon RX 7700 XT
- FXPT (path tracing): NVIDIA GeForce RTX 5070 Ti ou AMD Radeon RX 9070 XT, ou melhor, com todas as opções de ray tracing das configurações gráficas do jogo no máximo.

## HDR (opcional, Legacy e Enhanced)

- Uma tela compatível com HDR com "Use HDR" ligado nas configurações de vídeo do Windows. O CoreFX muda o jogo para uma swapchain HDR10 (PQ / BT.2020).
- O HDR é ligado no menu **CoreFX Addon** (aba **HDR** > **HDR Mode**), não no jogo. Por padrão ele está em **Off**: coloque em **On**. **Mudar essa opção exige reiniciar o jogo.**
- **Só no Enhanced:** o HDR do jogo precisa estar **desligado** e o **DLSS ligado**. O CoreFX HDR e o **DLSS Frame Generation** não funcionam juntos: o Frame Generation apresenta os próprios quadros sem passar pela conversão HDR, e a imagem para de atualizar. Desligue um dos dois, ou instale o [DLSS fix addon](https://github.com/clshortfuse/renodx/releases/download/snapshot/renodx-dlssfix.addon64) do RenoDX ao lado do executável do jogo.

## Software

- Jogo base: uma cópia original de Grand Theft Auto V.
- **RageOpenV.asi (recomendado, Legacy e Enhanced Singleplayer):** um substituto moderno do OpenIV.asi e do OpenRPF.asi. Necessário para carregar mods da pasta `mods`. (Baixe no [GTA5-Mods](https://www.gta5-mods.com/scripts/rageopenv))
- OpenIV.asi (Legacy Singleplayer, alternativa antiga): carrega mods da pasta `mods`. Vem com o [app OpenIV](https://openiv.com/) e pode ser instalado em OpenIV > ASI Manager. Substituído pelo RageOpenV.asi.
- OpenRPF.asi (Enhanced Singleplayer, alternativa antiga): carrega mods da pasta `mods`. (Baixe no [GTA5-Mods](https://www.gta5-mods.com/tools/openrpf-openiv-asi-for-gta-v-enhanced)). Substituído pelo RageOpenV.asi.
- ScriptHookV e Asi Loader (Legacy e Enhanced Singleplayer): necessários para os scripts carregarem direito. (Baixe em [dev-c.com](https://www.dev-c.com/gtav/scripthookv/)). O ASI Loader do Legacy é o `dinput8.dll`; o do Enhanced é o `xinput1_4.dll`.
- **CoreFX Package Installer:** vem nos dois arquivos Singleplayer e é aberto pelo `Install.bat` para você; não é preciso baixar nem rodar separadamente. Ele instala o pacote `.oivs` direto, sem precisar do app OpenIV. (Página do projeto: [GTA5-Mods](https://www.gta5-mods.com/tools/oiv-package-installer))
- **Observação para o Legacy FiveM:** esse pacote não tem instalador. Ele é copiado à mão; veja o guia de instalação do Legacy FiveM.

## Configurações do jogo necessárias

- **Shader Quality** e **Post FX** precisam estar em **Ultra (máximo)** nas configurações gráficas do jogo. Isso é necessário para os shaders do CoreFX carregarem: em configurações mais baixas o jogo usa outras variantes de shaders que o CoreFX não substitui, e o mod vai ficar errado.
- Se os shaders do CoreFX não estiverem sendo desenhados, aparece um aviso na tela: *"CoreFX: shaders not running"*. No menu principal ou numa tela de carregamento isso é normal. Se continuar enquanto você joga, veja **Configurações dos shaders > Avisos na tela**.
- **Só no Legacy:** Shader Quality precisa estar em High ou Very High, e Stereo 3D desligado.

## Opcional

- FiveM (multiplayer): o CoreFX é compatível com plataformas multiplayer.
- Microsoft Visual C++ Redistributable 14.40 ou mais novo (x64): necessário para o Intel XeSS no Legacy. A maioria dos PCs já tem. (Baixe na [Microsoft](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist))
- Drivers de vídeo: mantenha os drivers da sua GPU atualizados.

## Licença

- Todo arquivo do CoreFX vem com o `LICENSE.md` (a licença de usuário final do CoreFX, versão 2.1) e o `THIRD-PARTY-NOTICES.md`. Instalar ou usar o CoreFX significa aceitar esses termos; vale a leitura antes de começar. Os dois estão neste site, em inglês: a [licença](/license) e os [avisos de terceiros](/third-party-notices).
- O CoreFX é distribuído apenas pela página do CoreFX no Patreon e pelos links publicados em [corefx.me](https://corefx.me). Cópias de qualquer outro lugar não são licenciadas para você.
