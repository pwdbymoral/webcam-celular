# Webcam do celular

Janela para ligar e desligar a câmera do celular Android (app **IP Webcam**) pelo cabo USB e
usá-la no OBS, sem Wi-Fi e sem digitar comandos. Mostra também o estado: celular, bateria, túnel,
servidor e vídeo, e troca entre a câmera traseira e a frontal.

## Instalar (uma vez)

Dentro da pasta do projeto (o comando grava o caminho certo no atalho):

```bash
sed "s|@DIR@|$PWD|" local.moralzin.WebcamCelular.desktop > ~/.local/share/applications/local.moralzin.WebcamCelular.desktop
```

Depois abra **Webcam do celular** pelo menu de aplicativos. Requisitos: `adb`, Python 3 com
GTK4/libadwaita (já vêm no Nobara), IP Webcam instalado no celular com a permissão de câmera dada
e "Audio mode: Disabled", e Depuração USB ligada e autorizada.

## Usar em toda live

1. Conecte o cabo e **desbloqueie o celular com o PIN** (o programa nunca digita PIN).
2. Abra **Webcam do celular** e clique em **Ligar câmera**. Ele cria o túnel USB, abre o
   IP Webcam, toca em "Start server", confirma o aviso e fecha o anúncio sozinho (cerca de 30 s).
3. No OBS, use a fonte **IP Webcam (Navegador)** (cena `Teste IP Webcam`) com a URL
   `http://127.0.0.1:8080/video`. Se a imagem estiver preta, clique com o botão direito na fonte
   e atualize a página.
4. Para usar a **câmera frontal**, ligue a chave "Câmera frontal" da janela (só com o servidor no ar). A chave
   mostra sempre a câmera que o celular está usando. Ao reiniciar o servidor, volta para a traseira.
5. Ao terminar, clique em **Desligar câmera**.

## O que o botão Ligar faz no celular

- Mantém a tela acesa enquanto o cabo está ligado (`stay_on_while_plugged_in`). Sem isso a tela
  apaga, o celular bloqueia e a câmera do app para. **Desligar** restaura o valor original
  (guardado em `~/.cache/webcam-celular/stay_on`).
- Fecha e reabre o IP Webcam, para não depender de um estado antigo.
- Só toca na tela quando o IP Webcam está na frente.

## Se algo falhar

| Sintoma | O que fazer |
|---|---|
| "Celular não encontrado" | Reconecte o cabo; a depuração USB precisa estar ligada. |
| "Aceite o aviso…" | Aceite "Permitir depuração USB" na tela do celular. |
| "Celular bloqueado: desbloqueie…" | Digite o PIN; o programa continua sozinho. |
| Servidor "Parado" com o app aberto | Clique em Ligar de novo (ele reinicia o app). |
| Imagem preta ou congelada no OBS | Atualize a página da fonte de navegador. |
| Imagem girada | Deite o celular ou gire a fonte no OBS. |

## No terminal (opcional)

```bash
python3 webcam_celular.py status    # estado em JSON
python3 webcam_celular.py ligar
python3 webcam_celular.py desligar
python3 webcam_celular.py --teste   # autoteste dos leitores
```

## Limites conhecidos

- A versão grátis do IP Webcam mostra um anúncio a cada início de servidor. O programa o fecha
  pelo botão "Close"; se o app mudar esses textos, o passo falha e o programa avisa depois de 90 s.
- Os textos buscados são em inglês ("Start server", "OK", "Close"); com o app em outro idioma não funciona.
- Um só celular conectado por vez.
