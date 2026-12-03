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
5. Para aproximar a imagem, use o controle **Zoom** (1x a 5x). O app só aceita passos de 9 (100, 109, 118…), então o
   programa arredonda para o valor mais próximo. Volta a 1x ao reiniciar o servidor.
6. Ao terminar, clique em **Desligar câmera**.

## O que o botão Ligar faz no celular

- Mantém a tela acesa enquanto o cabo está ligado (`stay_on_while_plugged_in`), só para o celular
  não bloquear durante a abertura do app. **Desligar** restaura o valor original
  (guardado em `~/.cache/webcam-celular/stay_on`).
- Quando o servidor sobe, **apaga a tela** do celular. Com "Allow streaming in background" ligado
  no IP Webcam (uma vez, com a permissão "Sobrepor a outros apps"), a câmera continua com a tela
  apagada e bloqueada e gasta bem menos bateria (medido: de -233 mA para -25 mA líquidos).
- Fecha e reabre o IP Webcam, para não depender de um estado antigo.
- Só toca na tela quando o IP Webcam está na frente.

## Se algo falhar

| Sintoma | O que fazer |
|---|---|
| "Celular não encontrado" | Reconecte o cabo; a depuração USB precisa estar ligada. |
| "Aceite o aviso…" | Aceite "Permitir depuração USB" na tela do celular. |
| "Celular bloqueado: desbloqueie…" | Digite o PIN; o programa continua sozinho. |
| Servidor "Parado" com o app aberto | Clique em Ligar de novo (ele reinicia o app). |
| Imagem preta ou congelada no OBS | Propriedades da fonte > "Atualizar o cache da página atual". Se continuar preta, troque a URL por `http://127.0.0.1:8080/video?x=1` (mude o número a cada vez): isso força uma conexão nova. |
| Imagem girada | Deite o celular ou gire a fonte no OBS. |

## No terminal (opcional)

```bash
python3 webcam_celular.py status    # estado em JSON
python3 webcam_celular.py ligar
python3 webcam_celular.py desligar
python3 webcam_celular.py --teste   # autoteste dos leitores
```

## Limites conhecidos

- Sem o modo de segundo plano ligado no app, a câmera congela com a tela apagada.
- A versão grátis do IP Webcam mostra um anúncio a cada início de servidor. O programa o fecha
  pelo botão "Close"; se o app mudar esses textos, o passo falha e o programa avisa depois de 90 s.
- Os textos buscados são em inglês ("Start server", "OK", "Close"); com o app em outro idioma não funciona.
- Um só celular conectado por vez.
