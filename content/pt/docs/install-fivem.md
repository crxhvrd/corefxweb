---
title: Legacy FiveM
layout: steps
---

> [!NOTE]
> **Esta versão exige o nível de US$ 5 do Patreon.** Não há instalador: o pacote é copiado à mão, e ele precisa ir para **dois** lugares.

## Requisitos

1. **Importante:** se você já instalou versões antigas do CoreFX, precisa remover todos os shaders da pasta `FiveM.app\citizen\common\shaders\win32_40_final`.
2. Remova qualquer arquivo antigo de ENBSeries ou ReShade da pasta `plugins` do FiveM *e* da pasta raiz do GTA V. Eles podem se chamar `d3d11.dll`, `d3d12.dll`, `dxgi.dll`, `dxgi.asi` ou `ReShade.asi`. O CoreFX traz a sua própria versão do ReShade, só na pasta `plugins`. O `d3d12.dll` do CoreFX Singleplayer pode ficar, se você joga essa versão no mesmo jogo.

## O que vem no pacote

Depois de extraída, a pasta `CoreFX` tem duas pastas com o nome do lugar para onde o conteúdo vai. Nada é automático: você copia cada uma para o destino correspondente.
- `FiveM Application Data\`
   - `mods\aa_corefxPack.rpf`: o mod base. Obrigatório.
   - `mods\ao_corefxRoads.rpf`: **Classic Roads, opcional.** Pule este arquivo se não quiser as texturas de rua; ele é de longe o maior arquivo do pacote.
   - `plugins\`: `dxgi.dll`, `CoreFX.addon64`, `CoreFX\`, `reshade-shaders\` e `ReShade.ini`.
- `GTA 5 Root Folder\`: os mesmos arquivos sem o `dxgi.dll` do ReShade, para a pasta de instalação real do GTA V.

## Instalando o CoreFX {open}

1. Extraia o pacote baixado.
2. Copie o conteúdo de `CoreFX\FiveM Application Data\` para a sua pasta **FiveM Application Data**, de forma que `mods\` e `plugins\` se juntem com as que já estão lá. (Deixe de fora o `ao_corefxRoads.rpf` se não quiser o Classic Roads.)
3. Copie o conteúdo de `CoreFX\GTA 5 Root Folder\` para a **pasta raiz do GTA V**, a que tem o `GTA5.exe`.

> [!WARNING] **As duas cópias são obrigatórias.** A pasta `plugins` do FiveM recebe tudo, incluindo o `dxgi.dll` do ReShade. A pasta raiz do GTA V recebe tudo, menos essa DLL.

4. Abra o FiveM e coloque o brilho do jogo em torno de 40-50 %.

> [!WARNING] É muito importante estar com o DirectX 11 ligado e PostFX e Shader Quality em Ultra nas configurações do jogo, para evitar bugs visuais e ativar os novos recursos dos shaders. Isso também corrige as noites escuras demais em alguns climas, por causa de como o CoreFX interage com os shaders.

5. No jogo, aperte **Page Up** para abrir o menu do ReShade e abra a janela **CoreFX Addon**: é lá que ficam todas as configurações do CoreFX. Aperte **Page Down** para ligar ou desligar os efeitos do ReShade. A seção **Configurações dos shaders** explica o que tem no menu.

## Atualizando de um CoreFX anterior

1. Para manter as configurações do menu, antes copie o `plugins\CoreFX\Presets\CoreFX.ini` para um lugar seguro.
2. Remova a versão antiga como em **Desinstalando o CoreFX** abaixo, tanto das pastas do FiveM quanto da pasta raiz do GTA V.
3. Copie o pacote novo como em **Instalando o CoreFX**. Copiar por cima dos arquivos antigos pode deixar para trás arquivos que a versão nova não usa mais.
4. Coloque o `CoreFX.ini` de volta em `plugins\CoreFX\Presets`. As configurações que a versão nova adicionar começam nos valores padrão.

## Confira se está funcionando

1. Quando o jogo abre, o ReShade mostra um pequeno banner no topo da tela.
2. **Page Up** abre o overlay do ReShade com a janela **CoreFX Addon** dentro.
3. Quando você estiver no mundo do jogo, nenhum aviso laranja *CoreFX:* fica na tela. Se algum ficar, a seção **Solução de problemas** explica.
4. Upscaling > Anti-Aliasing: a linha **Running now** diz o que está desenhando o quadro. Com o FXRT ligado, a aba Ray Tracing não mostra nenhum aviso do FXRT.
5. Com o HDR ligado, a aba HDR diz **HDR is ACTIVE**.
6. No FiveM, confira num servidor que você sabe que roda sem um recurso de clima próprio: os arquivos de clima de um servidor podem substituir os do CoreFX.

## Desinstalando o CoreFX

1. Apague `aa_corefxPack.rpf` e `ao_corefxRoads.rpf` da pasta `mods` do seu diretório FiveM Application Data.
2. Apague os arquivos que você copiou para a pasta `plugins` do FiveM: `dxgi.dll`, `CoreFX.addon64`, `ReShade.ini` e as pastas `CoreFX` e `reshade-shaders`.
3. Apague também `CoreFX.addon64`, `ReShade.ini` e as pastas `CoreFX` e `reshade-shaders` da pasta raiz do GTA V, a não ser que você também use o CoreFX Singleplayer ali.
4. Reinicie o FiveM.

## Solução de problemas

- **Erro "ReShade Blocked"**
   - Se o FiveM fechar ou bloquear o ReShade (versão 5 ou mais nova), aperte **F8** no menu principal do FiveM para ver o log.
   - Procure uma mensagem de erro que começa com `script:reshade Blocked load of ReShade version 5 or higher...` seguida de um ID específico.
   - Abra o `CitizenFX.ini` na sua pasta FiveM Application Data.
   - Adicione a seção abaixo no fim do arquivo, trocando `ID:XXXXXX` pelo ID exato do seu log:

```
[Addons]
ReShade5=ID:XXXXXX acknowledged that ReShade 5.x has a bug that will lead to game crashes
```
