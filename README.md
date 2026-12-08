# Câmeras ao vivo na Fire TV com go2rtc + Home Assistant

Mosaico 3x3 com todas as câmeras ao vivo (atraso de ~1 s) numa **Fire TV Stick de 1 GB**, sem travar e sem quadros brancos.
Testado com um gravador Intelbras MHDX 1008 (base Dahua), uma câmera Tapo C200 e duas Fire TV Stick (AFTSSS, Fire OS 7).

## O problema

- O painel do Home Assistant com 9 câmeras ao vivo trava a Fire TV: o frontend do HA já ocupa boa parte de 1 GB de RAM.
- Uma página leve só com vídeo (MSE/WebRTC do go2rtc) roda, mas **o WebView da Fire TV deixa 1 ou 2 quadros brancos ou travados, ao acaso**. Isso acontece mesmo com só 4 vídeos. WebRTC foi pior: 4 quadros e o navegador fechou.
- O app da Intelbras (iSIC Lite) funciona porque não usa navegador. Ele abre uma conexão por câmera com o gravador (porta 37777, SDK da Dahua), decodifica no próprio app e desenha direto na tela. O gravador **não** monta um mosaico; não há canal de "multiview" por RTSP.

## A solução

1. O **go2rtc** (add-on do Home Assistant) recebe o substream RTSP de cada câmera.
2. Ele converte cada câmera em **MJPEG** (`ffmpeg:camN#video=mjpeg`), só enquanto alguém assiste.
3. Uma página HTML mínima (`www/tv-ao-vivo.html`), servida pelo próprio go2rtc, mostra a grade. Cada quadro é uma imagem JPEG trocada várias vezes por segundo: a TV só desenha imagens e não usa o decodificador de vídeo nem o player do navegador.
4. Um **vigia** em cada quadro reabre aquela câmera se não chegar imagem em 20 s, e a página recarrega a cada 30 min para limpar a memória do WebView.
5. O **Fully Kiosk Browser** na Fire TV abre essa página como página inicial.

Resultado medido: 8 câmeras ao vivo nas duas TVs, ~300 MB de RAM livres na TV (contra ~60 MB com vídeo), e o Home Assistant usando 20–30% de um Core 2 Duo enquanto as TVs assistem.

## Como montar

1. Instale o add-on **go2rtc** (repositório AlexxIT) no Home Assistant.
2. Copie `go2rtc.example.yaml` para `/config/go2rtc.yaml`, preencha usuários, senhas e IPs e rode `chmod 600`.
3. Crie `/config/go2rtc-www/`, copie `www/tv-ao-vivo.html` para lá e baixe o player do próprio go2rtc **antes** de ativar o `static_dir`:
   ```sh
   cd /config/go2rtc-www
   wget http://localhost:1984/video-stream.js http://localhost:1984/video-rtc.js
   ```
4. Ajuste a lista `cams` no HTML e reinicie o add-on.
5. Teste no computador: `http://IP_DO_HOME_ASSISTANT:1984/tv-ao-vivo.html`.
6. Na Fire TV, instale o Fully Kiosk e coloque esse endereço em *Settings › Web Content Settings › Start URL*.

Por que a página fica no go2rtc (porta 1984) e não em `/local` do Home Assistant: o go2rtc recusa WebSocket de outra origem, e a página precisa ser da mesma origem que ele.

## Extras

- **Câmera instalada de lado:** `.q[data-cam="9"] video { transform: rotate(-90deg) scale(0.5625); }` gira o quadro sem cortar.
- **Aba no Home Assistant:** um cartão `iframe` apontando para a página.
- **Ligar a TV e abrir pelo Home Assistant:** integração *Android TV* (ADB) + `homeassistant/scripts.yaml`. A tecla HOME acorda a Fire TV e liga a TV pelo HDMI-CEC; só abrir um app não liga a TV.
- **"Alexa, abrir câmeras":** `homeassistant/automations.yaml`, com os eventos de voz da integração *Alexa Devices*. Funciona, mas a Amazon pode levar até ~5 min para avisar o Home Assistant. Na própria Fire TV, "Alexa, abrir Fully Kiosk" abre na hora.

## Limites conhecidos

- **O Fully se reabre sozinho.** Se ele fica em segundo plano e o sistema o fecha por falta de memória, ele volta para a frente por cima de outro app. Solução usada: uma automação do Home Assistant que, 5 s depois de a Fire TV trocar do Fully para outro app, roda `am force-stop de.ozerov.fully` via ADB (`homeassistant/automations.yaml`). O custo é que reabrir o Fully leva ~30 s.
- **Ponte Hue emulada (`emulated_hue`) para a Alexa:** funciona, mas a Alexa trata os scripts como lâmpadas e os liga junto com comandos de luz em grupo. Não recomendado para isso.
- A conversão para MJPEG gasta CPU no servidor (~4% por câmera num Core 2 Duo).
- `static_dir` esconde a interface web própria do go2rtc.
- Abrir o app iSIC Lite na Fire TV pode deixar a tela em modo retrato. Para voltar: `adb shell settings put system accelerometer_rotation 0; adb shell settings put system user_rotation 0`.

## Licença

MIT. O `video-stream.js` e o `video-rtc.js` são do projeto [go2rtc](https://github.com/AlexxIT/go2rtc) (MIT) e não estão incluídos aqui.
