# Painel Automação

**Drivers Lab · Control4 DriverWorks**

A Control4 panel for running scenes and switching equipment from a single room icon. Configure the buttons in Composer Pro and use them from the Control4 app or a compatible touchscreen.

[Download the driver](https://github.com/driverslabr-C4/painel-automacao-control4/releases/latest) · [Português](#português-brasil)

![Painel Automação in grid view with example scene and switch buttons](painel-automacao.png)

*Example configuration in the Navigator panel.*

### What you can configure

- Up to **30 scene buttons** and **30 on/off switches** per driver instance.
- Separate Composer events for switch On and Off, with optional equipment state feedback.
- List or Grid layout. Set each button’s shape, system font and text size in the panel.
- Built-in image themes or a direct HTTPS image URL for an internal button.
- A main icon that opens the panel or directly activates the selected button.

### Install and configure

1. Open [Releases](https://github.com/driverslabr-C4/painel-automacao-control4/releases) and download **Painel_Automacao.c4z** from **Assets**.
2. In Composer Pro, choose **Driver → Add or Update Driver**, open the file and add **Painel Automacao** by **Drivers Lab** to the desired room. To update an existing project, update its current driver instance.
3. In **System Design → Properties**, use **Configuration Section** to select **Custom Buttons** for scenes or **Switch Buttons** for On and Off actions. Choose a **Button Slot** and give it a name.
4. In **Programming**, assign an action to the matching event. For example, connect **Custom Button 01 - Press** to your cinema scene. For a switch, program the matching **On** and **Off** events separately.
5. Set **Icon Click Behavior** to **Open Buttons Page**, make the icon visible in the room and choose **File → Refresh Navigators**. Open the panel in the app or on the touchscreen.

In Composer, open the driver’s **Documentation** tab for the full bilingual guide. It covers per-button appearance, feedback, built-in and URL images, main icon settings and troubleshooting.

### Initial setup and feedback

The controller needs internet access during initial setup. Installation registration uses the driver version, a controller-derived identifier and, when available, the project name.

For feature ideas or suggestions, email **Drivers Lab** at [drivers.labr@gmail.com](mailto:drivers.labr@gmail.com). For a technical issue, include the driver and Control4 OS versions, the Navigator type and the steps to reproduce it.

## Português (Brasil)

Painel Control4 para executar cenas e ligar ou desligar equipamentos a partir de um único ícone no ambiente. Configure os botões no Composer Pro e use o painel no aplicativo Control4 ou em uma tela sensível ao toque compatível.

[Baixar o driver](https://github.com/driverslabr-C4/painel-automacao-control4/releases/latest)

### O que você pode configurar

- Até **30 botões de cena** e **30 interruptores liga/desliga** por instância do driver.
- Eventos separados de ligar e desligar no Composer, com retorno de estado opcional pelo equipamento.
- Visualização em Lista ou Grade. Escolha o formato, a fonte do aparelho e o tamanho do texto de cada botão no painel.
- Temas de imagem predefinidos ou um link HTTPS direto para a imagem de um botão interno.
- Ícone principal para abrir o painel ou acionar diretamente o botão selecionado.

### Instalar e configurar

1. Abra [Releases](https://github.com/driverslabr-C4/painel-automacao-control4/releases) e baixe **Painel_Automacao.c4z** em **Assets**.
2. No Composer Pro, selecione **Driver → Add or Update Driver**, abra o arquivo e adicione **Painel Automacao**, da **Drivers Lab**, ao ambiente desejado. Se o projeto já tem o driver, atualize a instância existente.
3. Em **System Design → Properties**, use **Configuration Section** para abrir **Custom Buttons**, para cenas, ou **Switch Buttons**, para ligar e desligar. Escolha a posição em **Button Slot** e dê um nome ao botão.
4. Em **Programming**, associe uma ação ao evento correspondente. Por exemplo, vincule **Custom Button 01 - Press** à cena de cinema. Para um interruptor, programe os eventos **On** e **Off** separadamente.
5. Defina **Icon Click Behavior** como **Open Buttons Page**, deixe o ícone visível no ambiente e selecione **File → Refresh Navigators**. Abra o painel no aplicativo ou na tela sensível ao toque.

No Composer, abra a aba **Documentation** do driver para consultar o guia bilíngue completo. Ele explica a aparência por botão, retorno de estado, imagens predefinidas e por URL, configurações do ícone principal e diagnóstico.

### Instalação inicial e sugestões

O controlador precisa de internet na instalação inicial. O registro da instalação usa a versão do driver, um identificador derivado do controlador e, quando disponível, o nome do projeto.

Para enviar ideias ou sugestões de melhoria, escreva para a **Drivers Lab** em [drivers.labr@gmail.com](mailto:drivers.labr@gmail.com). Para relatar um problema técnico, informe as versões do driver e do Control4 OS, o tipo de Navigator e os passos para reproduzir o problema.
